# Nobody Gets to Sign Up

There is no sign-up page anywhere on my platform. There is one login, it works for every app, and the only way to get an account is for me to make you one.

It didn't start out that friendly.

![You sign in once at the Console, and every other app uses the same session](diagram.svg)

This is how signing in works, why it ended up this way, what broke, and what I'd do again.

---

## The One-Person Fortress

In the first version, the database function that created an account began with this line:

```sql
id := 1;
```

Every account got the ID `1`, so there could only ever be one. The first login on an empty database created it, and everyone after that was turned away. I didn't need a sign-up page, a list of users, or a way to keep strangers out. The primary key was my bouncer.

It also shaped my plan for forgotten passwords. Resetting one properly means sending an email or an SMS, both cost money, and I wasn't going to pay for that on a personal project. So the plan was:

1. Cut the internet access to the Console and the Auth service.
2. Delete my account.
3. Log in from the server itself, before anyone else could, and become user `1` again.

To reset a password, I would take my own platform off the internet. It made perfect sense at the time.

What happened was friends. I wanted to give a few people access to some of the apps, and a system that physically can't count to two is not great at that. The hardcoded ID went away (and [deleting a user](https://adityapunmiya.com/blogs/database#deleting-a-user) became a real question). In its place there's one administrator, any number of users, and a list of which apps each of them can open. A unique index still makes sure there is only one administrator, so a small piece of the fortress survived.

Logging in to an empty database no longer makes you the owner either. That now needs a switch I have to turn on from the server.

---

## One Front Door

Every app has its own website: Manager, Wallet, Tools. None of them has a login form. If you open Wallet without being signed in, it sends you to the Console with a note saying where you came from. You log in there, and you land back on the exact page you wanted.

The reason is laziness. I used to have two apps with [two logins](https://adityapunmiya.com/blogs/manager#logging-in-twice), and typing the same password twice was once too many. I don't want to build a login page for every new idea, and I really don't want to fix the same login bug in four places.

The part to be careful with is "send them back where they came from". If the Console believed any address in that note, somebody could send you a link to my real login page that drops you on their fake one afterwards. So the note doesn't contain an address. It contains a name, like `wallet`, and the Console looks that up in the list of apps you can open. The page within the app has to be a plain path, so `/transactions` is fine and `//evil.example` is not.

---

## What's in the Cookie

Your user ID and a long random token. That's all. Who you are, what you can open and when you signed in stay on my side, in Redis.

![The cookie holds a random token, and Redis only stores its hash](cookie.svg)

Redis doesn't store the token itself, only its SHA-256 hash. If somebody walked off with a copy of Redis, they'd have a list of sessions and no way to use any of them.

A session ends after 15 minutes of doing nothing, and after 12 hours no matter what. Because it lives on the server, signing out really is signing out: the session is deleted, and the cookie is worth nothing. The Console also lists every device you're signed in on, and you can end any of them from there.

The first version got a few things wrong here:

* **One device at a time.** Each login deleted the previous session, so signing in on my phone signed me out on my laptop. With one user this almost counts as a feature.
* **Every site got the cookie.** It was set for my whole domain, so the browser also sent it to the portfolio, which has no use for it. Now only the API addresses receive it, and JavaScript can't read it anywhere.
* **Goodbye came first.** Logout replied "Successfully logged out" and *then* deleted the session in the background, where nobody would notice if it failed. Now the session is deleted first, and if that fails, you're told.

---

## Passwords

Passwords are hashed with Argon2id, which is slow and hungry on purpose. Each guess costs 19 MB of memory and two passes over it, so guessing billions of them gets expensive.

It's hungry on my side too, and my server is small. So Auth hashes one password at a time and everybody else waits a moment in line. A hundred logins at once are slow, but they can't eat all the memory.

My first settings were weaker, and I had saved the hash without saving the settings. That made changing them awkward, because an old hash didn't say how it was made. Now every hash carries its own settings, and an old one is quietly upgraded the next time its owner logs in. That's the only moment it can happen, since it's the only time I have the password.

### Guessing

The first version counted requests per IP address. That stops one bored person, but not somebody with a thousand addresses. Login attempts are now counted per account too, so switching addresses doesn't help.

There was a quieter leak. If an email didn't exist, the old code said "no" immediately. If it did exist, it checked the password first, which took longer. Same message, different speed, and with a stopwatch you could find out who has an account. Now an unknown email gets a fake password check that takes just as long, purely for show.

---

## Forgetting Your Password

Email and SMS still cost money, so I borrowed two ideas from people who have thought about this longer than I have.

**New accounts work like Google Workspace.** I add your email, and the Console shows me a temporary password once. It lasts seven days, and until you replace it, you can't do anything else.

**Backup codes replace the reset email.** When you set your password, you get ten codes. If you forget it, one code and your email let you choose a new one. Each code works once, and using one signs you out everywhere, in case the person who knew your password wasn't you.

If a user loses their codes, I can give them a new temporary password. If *I* lose mine, it's back to the server and the old plan, minus unplugging the internet.

---

## Being Shown Out

The gateway has to know what you may open on every single request, and asking Auth each time would be a lot of asking. So it keeps a copy of the answer in Redis for ten minutes.

A copy can be wrong, and "you lost access, but not for another nine minutes" isn't good enough. So whenever I change what somebody can open, the copy is thrown away, and the next request asks again. When I disable an account, its sessions go with it. Changing your password ends your sessions on every other device.

---

## Would I Do It Again?

* **Hardcoding the user ID to `1`:** no, but it did its job for as long as I was the only user.
* **One login for every app:** yes. It's the part that makes a new app cheap to add.
* **Sessions in Redis:** yes. Being able to end a session right now is worth one lookup per request.
* **No sign-up page:** yes, for as long as I know everybody who has an account.
* **Backup codes instead of email:** yes at this size. With users I've never met, I'd pay for the emails.
* **Writing my own login:** yes, because I wanted to learn how it works, and the list of things I got wrong is what I learned. For something with customers, I'd use one that somebody else has already got wrong for me.
