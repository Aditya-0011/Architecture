# The Backend I Wrote Three Times

My portfolio needs somewhere to keep its projects, my work history and the messages people send me. That's a few lists and some forms. I've written the backend for it three times, in two languages, and the third time it turned into a platform.

I'd love to call that ambition. It was laziness. Every step here started with something I didn't feel like doing, and I've never worked so hard to avoid work.

![One Python app became two apps that each had their own login, which became a gateway with one login and separate services](diagram.svg)

---

## Medieval Times

The first version is from November 2024. It was written in Python with FastAPI, and it lived on DigitalOcean's App Platform. That works a lot like Vercel: push to the repository, and it's deployed. I didn't have to know what a server was. As a student I also had free credits for a year, so I didn't have to know what it cost either.

Then the year ended, and I forgot to delete the app. DigitalOcean didn't forget. It tried to charge me for three or four months, and failed every time, because my card had international payments switched off. I had accidentally built the world's worst billing protection. Then I noticed, and removed the app.

So I went looking for somewhere with fewer surprises, and landed on Oracle Cloud. Its free tier doesn't run out after a year, and it's generous enough that most of what I run still fits inside it. Even past the free part, a small Arm server with one core and 1 GB of memory is under nine dollars a month at list price. For services this small and a handful of users, that's plenty.

But these were real, empty servers, and nobody was going to deploy anything on them for me. My process was:

1. Install Python on the server.
2. Carry the repository over by SSH.
3. Create a virtual environment and install the packages.
4. Restart the service, and hope.

I got tired of that quickly, so GitHub Actions took over. It did exactly the same four things. I had automated the medieval times instead of leaving them. (These days it's [one button](https://adityapunmiya.com/blogs/servers#deploying-is-one-button), and it has opinions.)

### Finders Keepers

That version had a very simple way of creating the administrator. If there were no users yet, whoever logged in first became one. The answer was a cheerful "User created successfully".

It saved me from writing a setup page. It also meant that the only thing between a stranger and my portfolio was me being quicker. I was, luckily.

---

## Rewriting It in Go

In August 2025 came [Wallet](https://adityapunmiya.com/blogs/wallet), my expense tracker: a separate app, in C#, with a login of its own. Remember that login. It comes back.

It never needed a container. .NET can pack an app and everything it needs to run into a single file, so GitHub built that file and copied it over. The server didn't even need .NET installed. Compared to what Manager was going through, it was a spa day.

Around the same time, either Go became very popular or my Twitter feed decided that I should think so. I still don't know which. Either way it worked, and I learned Go.

Python had been getting on my nerves anyway. It was heavy for what it did, and I didn't want to look after it. I had learned Podman by then and was using it at work, so I could have put Manager in a container and fixed half of that in an evening. But I had just learned Go, and a person who has just learned Go doesn't want to hear about containers.

So in January 2026 I rewrote it with Fiber, one to one, the way Bun later went from Zig to Rust. It's a good way to learn: you already know what every answer should be, so anything that confuses you is the language and not the problem.

It was almost one to one. Login tokens became sessions in Redis, and requests got a rate limit. Finders keepers was gone too, for a while: only one email address was allowed in, and it was mine, typed straight into the code. And every wrong address started getting an insult instead of an error, which is the one feature that has survived everything since.

Deploying got easier without any container at all. Like Wallet, Manager was now one file, and in Go you don't even have to ask for it. You copy it over and restart, and there's no virtual environment to feed.

---

## Logging In Twice

Now I had two apps, and each of them had its own login. I'd sign in to Manager, open Wallet, and sign in again. Same person, same browser, one minute later.

That's the whole reason this platform exists. Not scale, not traffic. I was tired of typing my password.

The data was easy. Relatively. The apps were the hard part. Logging in had to come out of both of them and become [a service of its own](https://adityapunmiya.com/blogs/login), with something in front that checks who you are before anybody else hears about it. That became [the gateway](https://adityapunmiya.com/blogs/architecture#the-perimeter-haproxy--fiber-api-gateway). And what was left of the old backend, once the shared parts were gone, became Manager.

Then the pieces needed a way to talk to each other. I looked at plain REST with JSON, Thrift, Cap'n Proto and gRPC, and argued about it with an AI for hours. After all that careful research I chose gRPC, because it was the one I had never used.

Building the gateway, the login service and everything between them was painful, in the fun way. Most of what I know about it, I learned by breaking something at random and then finding out what it was for.

### Why I Use Containers Anyway

A few paragraphs ago I said Manager didn't need a container. It was one file, and it ran on its own. Today it runs in a container, and so does everything else. So what changed?

Nothing, really. One night in June 2026 I put Manager and the login service in containers because I wanted to see what would happen. There was no problem I was trying to solve. I had a solution, and it was getting lonely.

It turned out to be useful, though:

* **Everything is deployed the same way.** Manager is written in Go and Wallet in C#, but the server doesn't care. It starts, stops and updates them with the same commands.
* **Each app is locked in.** It gets [a read-only disk, no special privileges and a memory limit](https://adityapunmiya.com/blogs/servers#deploying-is-one-button). It's basically prison, but the uptime is excellent.
* **Going back is easy.** Every version I build is kept, so if the new one is broken, I run the previous one and we never speak of it.

I could have set all of that up for a plain file too. But it would have been more work, and I know me.

### Back to PostgreSQL

The Go version still used MongoDB, just like the Python one. Wallet had been on PostgreSQL from the start, and I liked it better there. Since I was taking everything apart anyway, the new Manager moved too. ([Why I left MongoDB](https://adityapunmiya.com/blogs/architecture#escaping-the-denormalization-trap-moving-to-postgresql) is in the main article.) I also wanted something like Dapper, which Wallet used: I write the SQL, it fills in the objects, and nobody tries to be clever. In Go, that turned out to be pgx.

Writing this, I opened the old Python code again. At the top of the login file there's an earlier version of the same function, commented out. It uses PostgreSQL. I had started in the right place, left, and needed a year and a half to walk back.

### Since I'm Here Anyway

The website had a shortcut of its own. It didn't ask a backend for anything. It connected straight to MongoDB and read what it wanted, which meant a public website was carrying the database's password around.

I was already building an API for the dashboards, so I thought I might as well build one for the portfolio too. The site now gets a key that opens six routes and nothing else, and it has no idea what database I use.

That had a side effect I like more than the original reason. If my website is just somebody with a key, then somebody else's website can be too. Anyone I give Manager to can run their own portfolio from it, on their own domain.

---

## Things That Went Wrong

### Moving Day

The website was the last one to leave MongoDB. I switched it to the new API at 00:49 on a Sunday, in a single commit touching forty files. As you do.

The next six commits all came that same afternoon, and the last one was at 14:13. Most of that was the 404 page. It shows a random joke that comes from the gateway, and I moved that one joke through three different ways of fetching it before it worked in production. One of those commit messages is just my opinion of the hosting company. It's not suitable for this website.

The page that tells you nothing is here was the hardest one to get there.

### An Empty Inbox Is Not an Error

When Manager first became its own service, asking for my messages when I had none returned "not found". The same went for projects, experience and technologies. So a brand new, perfectly healthy account looked broken on every page.

No messages is an answer. It's a slightly sad one, but it's an answer. Now you get an empty list.

### 1 Yrs

Manager works out how long I spent at each job, which sounds like one subtraction. But two roles can overlap, and a month shouldn't count twice. Some dates have a day and some don't. And one of them is "Present", which changes every month.

I got there in the end, and then for months it told people about jobs that lasted "1 yrs".

---

## Would I Do It Again?

* **Starting on a platform that deploys for me:** yes. It's the right place for a first version. Put the end of the free year in your calendar.
* **Deploying by hand over SSH:** once. Everybody should do it once, so they know what the pipeline is doing for them.
* **Rewriting it in Go:** yes. A container would have been the sensible answer. I'd have learned a lot less.
* **Using containers when one file was enough:** yes. I started without a reason, but I have three now.
* **Changing the language first and the database later:** yes. When something broke, I knew which one to blame.
* **Letting the first visitor become the administrator:** no. I then accidentally [did it again](https://adityapunmiya.com/blogs/login#the-one-person-fortress) in the login service, and have since fixed it.
* **Splitting it into services:** to learn, yes. To stop logging in twice, there are shorter ways.
* **gRPC because I'd never used it:** yes. That's a bad reason at work and a very good one at home.
* **An API between the website and the database:** yes, and earlier. That one is worth it even with a single project.
* **Moving the whole website in one commit at midnight:** no. I'd do it page by page, and start with the 404.
* **Being this lazy:** every time. It's the only reason any of this got built.
