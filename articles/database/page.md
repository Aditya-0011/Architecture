# A Slightly Paranoid Database

Most applications connect to their database with an account that can do everything. It can read every table, rewrite every row and, on a bad day, drop the lot. Then we spend years carefully making sure nobody ever gets to use that account except us.

I went the other way. I assumed that one day somebody *will* be sitting inside one of my services, typing whatever they like, and asked what the database should say to them. The answer is mostly "no".

![Four services share one PostgreSQL server, and each role can only enter its own schema](diagram.svg)

There is one PostgreSQL server and one database, with a schema for each service. ([How three servers became one](https://adityapunmiya.com/blogs/architecture#three-database-servers-a-self-inflicted-wound) is its own small tragedy.) This is why it's locked down the way it is, what went wrong along the way, and which parts I'd build again.

---

## Four Services, Four Locked Rooms

Every service logs in as its own role, and a role can only enter its own schema. Manager can't peek at my grocery expenses, not because Manager is polite, but because PostgreSQL won't open the door.

Inside its own room, a service still doesn't get to touch the furniture. It can look at most tables, and that's it:

```sql
revoke insert, update, delete on table wallet.transaction from wallet_service;
grant select on table wallet.transaction to wallet_service;
```

The tables belong to a separate owner role that no service ever logs in as. So here is what a very ambitious intruder gets, logged in as Wallet:

```text
insert into wallet.transaction ... 'free money', 1000000
ERROR:  permission denied for table transaction

drop table wallet.transaction
ERROR:  must be owner of table transaction
```

Those are the real replies. Nobody becomes a millionaire this way.

Some things can't even be read. Auth can check that you *have* recovery codes and when they were made, but the column with their hashes is off limits to the service itself. PostgreSQL lets you grant access to individual columns, which is the kind of feature you never think about until you're paranoid enough to need it.

The locks do have a limit: whoever controls Wallet can still read what Wallet reads and call what Wallet calls. They just can't drop a table, wander into another schema, or write anything I never made a procedure for.

---

## The Only Way In

If a service can't write, how does anything ever get saved? It asks. Every change goes through a stored procedure that does one specific thing: edit a transaction, delete a category, change a password.

Security is half the reason. The other half is that I like SQL, I like seeing exactly what hits the database, and I'd rather do the work next to the data than drag rows across the network first.

![The Wallet service can call a stored procedure, but its direct writes are rejected](write.svg)

The trick is two words, `security definer`. A normal function runs with the caller's permissions. A `security definer` function runs with its *owner's*, so for the length of one call, the service borrows exactly enough power to do one approved thing. Like a hotel minibar: you may have the peanuts, but you don't get the keys to the kitchen.

That borrowed power comes with two classic traps. My first version walked into both.

**Trap one: names.** Inside a function, `transaction` means "whichever `transaction` table you find first", and PostgreSQL looks through a list of schemas to find it. If an intruder can slip a lookalike into that list, my trusted function will happily run it with the owner's permissions. So every one of these functions now ends the same way:

```sql
$$ language plpgsql security definer set search_path = '';
```

An empty search path means the function trusts no names at all. Everything has to be spelled out in full, schema included.

**Trap two: generosity.** When you create a function, PostgreSQL lets *everybody* run it. By default. Quietly. So every script now takes that back and hands each function to one role by name:

```sql
revoke execute on function wallet.delete_transaction(int, int) from public;
grant execute on function wallet.delete_transaction(int, int) to wallet_service;
```

Forgetting either one breaks nothing and shows no error, which is how both survived until I went through the SQL looking for trouble.

### Saying No Politely

Procedures don't throw errors at the service. They return a small number: `-1` for success, `1` for "not found", `3` for "something still depends on this", and so on. The service turns that into a proper answer, and the user is told to deal with the category's transactions first, instead of a wall of PostgreSQL.

If something truly unexpected happens, the procedure undoes everything it did, writes the details to the database log, and returns `2`. Half-finished work never survives, and the internals never reach the browser.

---

## No Foreign Keys (Yes, On Purpose)

There isn't a single foreign key in my database.

It's a habit, and I know where I got it. I worked on a system where they didn't fit: the data was split across separate databases, and a foreign key can't cross one. The big tables were partitioned, so every key would have had to drag the partition columns along. And every write already went through a function that checked the parent row itself. After enough of that, writing the checks and the deletes by hand became muscle memory, and I brought it here.

I kept it for two reasons. Between schemas, it keeps the services apart: if Wallet's tables pointed at Auth's, Wallet's data couldn't move to a database of its own without a divorce first. Inside a schema, it's simply how I like to write deletes. A procedure could delete the parent and let a foreign key with `ON DELETE CASCADE` take the children, and that would work fine. I prefer every delete spelled out, so I can read one function and know what will be gone.

What happened? Ghosts, almost immediately. Editing an experience in [Manager](https://adityapunmiya.com/blogs/manager) and removing a position took it off the list I sent, but not out of the table. The row just stayed there, along with its links to projects, because I hadn't written the delete. The fix was thirteen lines, and the lesson was that "by hand" means *all* of it.

### Two Requests Walk Into a Table

Say I delete the category "Groceries" in one tab, while my phone saves a transaction *in* "Groceries". The delete looks for transactions, finds none, and carries on. The save looks for the category, finds it, and carries on. Both checks passed, both are correct, and I now own a transaction that belongs to nothing.

A foreign key would handle this by locking the parent row, so without one, the procedures do that themselves. They lock the category *before* they look at anything:

```sql
-- adding a transaction: "I'm using this, don't remove it"
select type into i_category_type from wallet.category
where id = p_categoryId and userId = p_userId for share;

-- deleting a category: "everybody out"
perform 1 from wallet.category
where id = p_id and userId = p_userId for update;
```

Any number of transactions can hold the first kind of lock together. The second kind waits for all of them to leave, and nobody new gets in while it's held.

![Adding a transaction locks the category, so the delete waits and is then refused](race.svg)

With two connections racing each other, whoever comes second waits for the first to finish, looks again, and gets a clean refusal: "still in use" for the delete, "category not found" for the save. Orphans created: zero.

---

## Totals Without a Midnight Job

[Wallet](https://adityapunmiya.com/blogs/wallet) keeps running totals: all time, this month and this week. Adding up every transaction on every page load would work, but doing the same sum all day for an answer that rarely changes felt silly even to me.

So the totals live in one row per user, and the procedure that saves a transaction updates them in the same step. Either both happen or neither does. That row also gets locked first, so two purchases saved at the same instant queue up instead of overwriting each other's math.

But who sets "this month" back to zero on the first? The usual answer is a scheduled job at midnight, which is one more thing that can silently not run. Mine is lazier. The row remembers when it was last touched, and if that was before this month began, its monthly total counts as zero. The month resets itself by nobody doing anything, which is my favorite kind of engineering.

The first version only did half of that. Saving a transaction checked the date, but reading the totals didn't, so on the first of the month Wallet cheerfully showed last month's spending until I bought something. Now Wallet can't read that table at all. It has to ask a function, and the function knows what day it is.

There's also `reconcile_user`, which recalculates everything from the transactions. No service is allowed to call it. That one is for me, by hand, on the day I stop believing my own numbers.

---

## Deleting a User

Four services hold pieces of a person, so deleting an account means deleting in four places.

A foreign key could have done it. PostgreSQL allows them between schemas, and with `ON DELETE CASCADE`, deleting the account would take the rows in the other three schemas with it. Auth wouldn't even need permission to touch those tables, because PostgreSQL runs the cascade as the owner of the table being cleaned. One line per table, and no way to leave a leftover row.

I didn't, for two reasons. It ties every service's tables to Auth's, which is the thing I was avoiding. And a cascade only knows about rows. Tools also has [published pages](https://adityapunmiya.com/blogs/notes#then-i-made-them-public) sitting in Cloudflare R2, and no foreign key is going to go and delete those. Each service has to clean up after itself, so the gateway runs the errand.

![The account is disabled, three services purge in parallel, and the account is deleted last](delete.svg)

1. **Disable the account** and end its sessions. Whatever happens next, that user is out.
2. **Ask Manager, Wallet and Tools to purge** everything they hold, all at the same time.
3. **Delete the account itself**, but only if all three succeeded.

The order is the whole design. Suppose Wallet is down halfway through. The account still exists, disabled, sitting in the Console with a message saying exactly which service failed and a button to try again. Do it the other way around, and the account is gone while its expenses live on, belonging to a user nobody can look up anymore.

Trying again is safe, because purging somebody who is already gone deletes zero rows and calls it a success.

The first version had none of this. Deleting a user removed the account, and whatever they had in the other services stayed behind. That's why the Console also has an orphan report: each service lists the user IDs it holds data for, the gateway compares them with the accounts that really exist, and leftovers can be purged from there.

---

## Would I Do It Again?

* **A database server per service:** no. [Tried it](https://adityapunmiya.com/blogs/architecture#three-database-servers-a-self-inflicted-wound), buried it.
* **A schema and a role per service:** yes, on any project. It's a few lines of SQL per service, and it's the part I'd copy first.
* **Every write through a procedure:** yes, but I'd know the price going in. Rules live in two languages, one new field means touching the table, the procedure, its permissions and the service, and all of it needs tests against a real PostgreSQL.
* **No foreign keys:** between services, yes, so each one can still move out. Inside a schema, it's a preference: a procedure and a cascade get along fine, but I like seeing every delete written down.
* **Totals that reset themselves:** yes, with the date check on the reading side from day one.
* **Deleting users through the gateway:** yes, if the services are really separate, and before the first user instead of after. In a single application, I'd let one function or a cascade do it.
