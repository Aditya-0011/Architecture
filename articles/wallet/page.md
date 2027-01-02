# The Wallet That Couldn't Hold Ten Rupees

I built an app to track my money. It worked. Then I rewrote it, and the largest amount it could store was ₹9.99.

It got better. This is why I wrote my own, why it's the only service I run that isn't written in Go, and how an amount gets from a text box to the database without losing a single paisa on the way.

![An amount travels as text, becomes a decimal in C#, and is stored as an exact number](diagram.svg)

---

## Why Write a Wallet

There are plenty of expense trackers, and most of them are better than mine. I didn't need one more. But I had only written C# at work, and I wanted to learn .NET from the beginning. I learn by building something I'll have to live with.

So it does what I need and stops there: income, expenses, categories, totals for the week, the month and all time, a history of every edit, and an export to Excel. It isn't an accounting system. No accountant has been harmed.

### The Same Class, Twice

C# has been around long enough to have several ways of saying the same thing, and trying them was half the fun. Take a constructor. This is the one we all learned in our OOP classes:

```csharp
public sealed class InitiateUserResult
{
    public DateTime StartDate { get; }
    public short Outcode { get; }

    public InitiateUserResult(DateTime startDate, short outcode)
    {
        StartDate = startDate;
        Outcode = outcode;
    }
}
```

And this is the same class in Wallet today:

```csharp
public sealed class InitiateUserResult(DateTime startDate, short outcode)
{
    public DateTime StartDate { get; } = startDate;
    public short Outcode { get; } = outcode;
}
```

The constructor moved up into the first line, and the part where you copy everything by hand is gone. It's called a primary constructor, and it's a small thing until a class has fourteen fields. One of mine does.

It pays off most where a class only needs a few things handed to it. My services take a database connection and some options in that first line and simply use them, with no private fields and no copying.

---

## Why C# and Not the Others

Ask almost any language for `0.1 + 0.2` and you get `0.30000000000000004`. Computers store fractions in binary, and a tenth doesn't fit. For a game, nobody cares. For money, it's how a balance ends up one paisa off with no explanation.

What you want is a decimal type, which counts the way people do. That narrowed the list quickly:

* **Go**, which I use for everything else, doesn't have one. You add somebody's package and trust it with your money.
* **JavaScript** doesn't have one either.
* **Python** does, in its standard library, but Python is heavier than I want for a small service that runs all day.
* **Java** has `BigDecimal`. It also has a big appetite for memory, and tuning a JVM is the last thing I want to do with an evening.
* **C#** has `decimal` built into the language. You write `0.1m + 0.2m`, you get `0.3`, and you move on with your life.

I wanted to learn .NET, and it had the type I needed. That was the whole meeting.

In fairness to the ones I turned down, the last time I looked, Wallet was using about three times as much memory as each of the Go services. Still very little. But I did notice.

---

## Keeping Every Paisa

Having `decimal` in one place isn't enough. An amount passes through a browser, a gateway, a service and a database, and it only takes one of them to round it.

So for most of the trip, an amount isn't a number at all. It's text. The browser sends `"149.50"`, the gateway passes it along without ever doing math on it, and C# turns it straight into a `decimal`. PostgreSQL stores it as `numeric(15,2)`, which is exact too. On the way back, the same thing happens in reverse.

The browser does have to do a little arithmetic, to show what's left after expenses. JavaScript can't be trusted with that, so a small library called bignumber.js does it instead.

There is one exception. Excel only knows ordinary floating-point numbers, so the export converts each amount at the very last step. I kept my numbers exact all the way to the door and then handed them to Excel. We all have to make peace with Excel.

### The Decimal That Never Adds

Now the confession. I picked C# for its `decimal`, and Wallet never adds two of them together.

All the totals are worked out inside PostgreSQL. The browser subtracts one number with its library. Excel gets its own version. Between them, C# reads the text, holds the amount for a few milliseconds and passes it on. Go could have handed the same text straight to the database and nobody would have known.

It isn't completely useless. C# won't let you mix a `decimal` with an ordinary floating-point number unless you write the conversion yourself. So the only places in Wallet where an amount stops being exact are the ones in the export, where I typed it on purpose. It's less of a calculator and more of a bodyguard.

But the thing that really keeps my money exact is boring: it travels as text, and the database does the math.

### Checking It Four Times

An amount has to be more than zero, with at most two decimals. The form checks that, then the gateway, then the service, and then the database.

The last one was missing at first. PostgreSQL doesn't complain if you give a two-decimal column three decimals. It rounds, quietly, and says everything went well. For a column that holds money, that's a little too relaxed. Now the procedure refuses the amount instead.

---

## Things That Went Wrong

### ₹9.99

The first Wallet, from August 2025, was a single C# app with [its own login](https://adityapunmiya.com/blogs/login#one-front-door), and its amounts had no limit at all. When I [split everything into services](https://adityapunmiya.com/blogs/manager#logging-in-twice) almost a year later, I rewrote it, and this time I was going to be precise about it.

In PostgreSQL, `numeric(3,2)` looks like "three digits, then two decimals". It means three digits *in total*, two of them after the point. So the biggest number that fits is 9.99.

I had put it on every amount in the new wallet, including the all-time totals. A cup of tea was fine. Lunch was an error. The fix was changing a 3 to a 15, fifteen times.

### The Month I Earned Nothing

Three days later came the better one. Every category has a type: 1 for income, 2 for expense. The SQL that keeps the totals believed it was 0 for income and 1 for expense, because in the old Wallet, it was. I had changed the numbers and brought the old math along.

![Income was added to the expense total, and expenses were not added anywhere](mixup.svg)

So income was counted as an expense, and expenses weren't counted at all. According to my own wallet, my salary was my biggest problem and everything I bought was free.

Nothing crashed. Every transaction was saved correctly, the page looked lovely, and the totals were nonsense. That's the thing about money software: it's perfectly happy to be wrong.

It's also why there's now a function that recalculates my totals from the transactions, and tests that check them against a real database. [How those totals work](https://adityapunmiya.com/blogs/database#totals-without-a-midnight-job) is in the database article, along with the time last month's spending refused to leave.

### A Slow Hello

.NET normally compiles parts of your code while it runs, so the first request after a restart pays for everybody. In a test with the same limits my server has, that first one took around 600 milliseconds. After that, listing transactions took about one.

You can ask .NET to do most of that work during the build instead. It's one line, and the first request dropped to about 250 milliseconds. The app got bigger in return. For something that restarts only when [I deploy](https://adityapunmiya.com/blogs/servers#deploying-is-one-button), nobody but me would ever have noticed. I noticed.

### It Wasn't Me, It Was You

If you cancel an export halfway, Wallet is supposed to note that you left. Once in four hundred times, it noted that it had crashed instead. Most software blames the user for everything. Mine was taking the blame for people who had simply walked out.

It has since learned to wait a second and check who left whom. ([How I caught it](https://adityapunmiya.com/blogs/servers#one-in-four-hundred) is in the servers article.)

---

## Would I Do It Again?

* **Writing my own wallet:** yes, to learn. To simply track expenses, no. Download one.
* **C# for it:** yes, because I got to learn it on something real. For `decimal`, no. It turned out I didn't need it.
* **A second language on the platform:** only because learning it was the point. Everything the services share has to exist twice now, once in Go and once in C#.
* **Primary constructors:** yes. I don't miss the copying.
* **Sending money as text:** yes, always. It looks odd for about a day.
* **Checking the amount in the database too:** yes, from the start. It's the last place that can say no.
* **Writing the totals without tests:** no. The wallet was wrong and looked fine, which is the worst combination there is.
