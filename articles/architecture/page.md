# Over-Engineering My Personal Platform (Because Why Not?)

I could have thrown together a basic template for this portfolio and called it a day. But where is the fun in that? 

I wanted a whole personal ecosystem, with a foundation solid enough to survive whatever chaotic backend idea I have next. The portfolio website is just one client of it, and probably the most sensible one.

None of this appeared overnight. It got here the traditional way: by rewriting things that already worked. It started as a monolithic Python backend, which I rewrote as a Go REST API for two reasons: I wanted to learn Go, and I wanted to stop paying for Python's heavy runtime. The admin dashboards went through two rounds of their own in JavaScript and Bun, because why should the backend have all the fun? ([The backend I wrote three times](https://adityapunmiya.com/blogs/manager) has its own article.)

Those monolithic REST APIs were perfectly fine for a simple website, which was exactly the problem. The moment I added a second project, an expense tracker, I had a second login to go with it, and every idea after that would have needed authentication, rate limiting and all the usual boilerplate again. I also genuinely wanted to learn how distributed systems work, and it's much safer to learn that on a platform where the only angry customer is me.

So I threw the monolith out and built a strictly-typed microservice platform from scratch, with authentication and routing pulled out so any future service can plug into the grid for free. Here is how I wired together Go, gRPC, React, and a slightly paranoid PostgreSQL setup to make it happen.

Let me be honest about the motives, because "distributed systems" sounds a lot nobler than the truth. Reason one: pure, industrial-grade laziness. Reason two: I wanted to learn. I refuse to rebuild authentication for every new idea, and I refuse even harder to patch the same vulnerable package in five repositories at midnight, praying I didn't forget a flag in repo number four. A shared library fixes the copy-paste; it does nothing for the "now update it everywhere" part. I'll happily repeat work when it adds value. This added nothing but anxiety. (Yes, today an AI agent would do those five updates without complaining. When I poured this foundation, agentic coding was still learning to walk.)

It has since learned to run. Agents helped me audit this platform and build a good part of what came later, and more than one bug in these articles was found that way. And honestly, an agent could build most of this today, faster than I did, and probably without giving my wallet a limit of ₹9.99. I'm fine with that. An agent can take care of the laziness. The learning is the one part nobody can do for me. The decisions are still mine, and so is the blame.

---

## The Grand Plan

The architecture relies on strict isolation. The frontends talk exclusively to a central API perimeter, which handles the dirty work before passing clean, binary payloads down to the internal backend services.

![Architecture Diagram](diagram.svg)

---

## The Perimeter: HAProxy & Fiber API Gateway

All external ingress traffic first passes through **HAProxy**, which sits at the absolute edge of the production infrastructure. It acts as the primary reverse proxy and entry point, handling:
* **TLS Termination & HTTPS Enforcement:** Automatically redirects HTTP to HTTPS (`*:443 ssl crt`) and manages SSL certificates.
* **Domain ACL Routing:** Routes traffic based on subdomains (`auth.api.adityapunmiya.com`, `manager.api.adityapunmiya.com`, `wallet.api.adityapunmiya.com`, `tools.api.adityapunmiya.com`) directly to the backend gateway cluster. One more address skips the gateway and goes to the [deployment tool](#bare-metal-deployment), because something has to answer the door while the gateway itself is being replaced. Any hostname it doesn't recognize gets a flat `404`.
* **Edge Compression & Headers:** Applies dynamic `gzip` compression for JSON/text responses, strips client-supplied forwarding headers and caps each source IP at 200 requests per 10 seconds.
* **Health Checks & Telemetry:** Monitors backend availability with an HTTP health check that also confirms the gateway can reach Redis. The stats page is welded to localhost and only reachable through an SSH tunnel, because a dashboard facing the open internet is an invitation.

The API gateway itself is built using Fiber, a ridiculously fast web framework for Go. 

The gateway executes no business logic, with one deliberate exception I'll get to later (deleting a user). Its entire job is to keep the noise out. It intercepts incoming traffic, handles rate-limiting via Redis to stop script kiddies from spamming my endpoints, and manages three distinct authentication lanes:
* **The Admin Dashboards:** Authenticate via secure, Redis-backed session cookies. The `__Secure-session` cookie is scoped strictly to `api.adityapunmiya.com`, so the websites themselves never even see it.
* **The Public Portfolios:** Communicate via per-user API keys, stored only as SHA-256 hashes. A key can reach exactly six routes: four that read portfolio content, one that delivers contact messages, and one that asks whether a chatbot visitor has run out of questions. Everything else slams shut. The gateway caches a key's identity so it doesn't have to ask Auth on every page view, but that cached copy is on a strict diet: a user id, "may use Manager", and its allowed origins. No email, no other apps, and never the admin role, even when the key belongs to me.
* **The AI Assistants:** Authenticate with access tokens, issued through OAuth or created by hand in the Console. Either kind opens exactly one route, `/mcp`, and nothing else. There is no cached copy here, not even one on a diet: Auth checks the token on every single request.

Password guessing gets its own speed bump: login attempts are capped per account, not just per IP, so rotating through a pool of proxies buys an attacker nothing. And when I disable a user, their API key dies on the very next request instead of lingering until some cache happens to expire.

Yes, portfolios, plural. Anyone I give Manager access to can run their own portfolio on this platform, even from a completely different domain like `xyz.com`. They register that domain against their key in the Console, and the gateway opens a second, strictly cookie-free CORS lane just for it. An unregistered site gets nothing, and even a registered one can never ride on somebody's logged-in session.

The gateway itself only listens on localhost, so there is no sneaking around HAProxy, and it only believes forwarded client IPs when they come from HAProxy. Spoofing your way past the rate limiter with a fake header doesn't work.

Once a request passes the gauntlet, the gateway wraps the request in a 9.5-second deadline context (giving services a safe margin before HAProxy drops the connection), translates the JSON payload to Protobuf, and fires a lightweight binary gRPC call into the internal backend cluster.

---

## Internal Contracts via gRPC & Buf

When you split a monolith into microservices, keeping internal communication in sync across different codebases can quickly turn into a nightmare of broken endpoints and mismatched JSON. To kill this friction forever, the API gateway and internal backend services communicate strictly over gRPC using Protocol Buffers (`.proto`).

Why gRPC? Because I wanted to play with it, and I won't pretend otherwise. The textbook contenders for service-to-service calls are gRPC, Cap'n Proto and Thrift. Cap'n Proto had about three tutorials and a mailing list, and Thrift is the kind of project people politely stop recommending for new work. So gRPC won the way the last person standing wins a tournament.

I manage all schemas centrally using **Buf**, which is what turned gRPC from painful into pleasant. It lints my schemas, complains when I get sloppy, and generates the exact structs my services expect. Bad data gets stopped at the door too: `protovalidate` puts the validation rules right inside the `.proto` files, so nonsense is turned away before my application logic ever has to meet it.

Right now, the cluster runs four isolated microservices in two languages, because one would have been too easy:
* **Auth Service:** The central identity provider (Go). It handles SSO (Single Sign-On) for the entire ecosystem, decides who is allowed into which app (and, for Tools, into which individual tool), and issues API keys and the access tokens AI assistants use.
* **Manager Service:** The headless CMS (Go). It drives the CRUD operations for work experiences, portfolio projects, and incoming contact messages, with every row belonging to its own user. It also remembers which AI model the portfolio chatbot should use.
* **Wallet Service:** My personal expense tracker (C# / .NET). Not an accounting system and not double-entry bookkeeping: it records income and expenses in categories, keeps running totals for all time, the month and the week, remembers every edit, and exports to spreadsheets, all through locked-down PostgreSQL stored procedures. Why C# when everything else is Go? I wanted to learn .NET properly, and money was the perfect excuse. C# ships a native `decimal` type built for exactly this, while Go makes you import a third-party package and hope. Java has `BigDecimal`, but I had already shipped C# at two jobs, and new-language anxiety is not something I want anywhere near my finances. (When I rewrote it for this platform, it couldn't store more than ₹9.99. [That story](https://adityapunmiya.com/blogs/wallet) has its own article.)
* **Tools Service:** The newest arrival (Go), and my personal toolbox. It stores **Folio** markdown notes in virtual folders, with per-user quotas and an exclusive edit lock so the same note can't be edited in two places at once, plus saved **Stencil** patterns. Notes can be encrypted so that even the server can't read them, and plain notes can be published as public pages (more on both below). It can search inside notes too, and when an assistant edits one, the old text is kept for 30 days in case I disagree. It is also the first real test of that "plug into the grid for free" promise: it was added long after everything else, without touching how authentication, sessions or rate limiting work.
* **Future Services:** There will be more. There is always one more. The slot is ready, and only my free time is rate-limited.

And a private network is not a security strategy, so the gateway still has to prove itself. Every gRPC call carries a shared bearer token, and the services bind only to a private IP. If you aren't the gateway, the grid doesn't want to hear from you.

---

## Escaping the Denormalization Trap (Moving to PostgreSQL)

As the first real-world stress test of this platform, I migrated my public-facing website from a legacy MongoDB cluster to this new architecture. 

MongoDB was great for fast document reads, but it introduced a structural flaw: the denormalization trap. To avoid slow joins, MongoDB encourages embedding documents inside other documents. But when a piece of data changes, that update has to be manually propagated across multiple documents. 

Yes, modern MongoDB supports multi-document transactions to prevent data fracturing during network hiccups, and they work. But once your updates routinely span multiple documents, you are asking a document database to behave like a relational one, and paying for it in performance and complexity. My take: if you need all of that, use an RDBMS. Maintaining it on MongoDB was a hellhole I had no interest in managing.

PostgreSQL made the whole problem disappear. Each fact lives in one row, so I update it once and everything that points at it is simply correct. Transactions are the normal way of working, not a special occasion.

It also lets me do the work where the data already lives. Instead of dragging raw rows across the network to process them in Go, or writing a MongoDB aggregation pipeline nobody will ever dare to edit, I call one SQL function and get back exactly what I need.

### Three Database Servers: A Self-Inflicted Wound

In the first version of this platform, Auth, Manager, and Wallet each got their very own PostgreSQL server. On a whiteboard, it looked gorgeous: pure isolation, textbook microservices, not a single shared byte.

In production, it was an absolute nightmare.

Three servers meant three rounds of version upgrades, three backup jobs to babysit, three sets of credentials to rotate, and three configurations to tune and then slowly watch drift apart. Worse, every one of them reserved its own slice of memory and CPU just to sit there looking busy. On hardware as modest as mine, that is a crime.

And that was only three. The whole point of this platform is dropping new services into the grid for free, except "free" now came with a brand new database server attached. Every future idea would have meant yet another instance to patch, back up, and lie awake worrying about. The architecture I built to make new services cheap was quietly making them expensive.

So I killed them. There is now **one PostgreSQL server and one database**, carved into logically separated schemas: `account` for Auth, `portfolio` for Manager, and `wallet` for Wallet. One thing to upgrade. One thing to back up. One pool of memory that actually gets used.

The decision paid for itself the first time I built something new. When the Tools service came along later, it didn't get a server, a backup job or a set of credentials to babysit. It got a `tools` schema and a role, and that was the whole database story.

There is a catch, of course: if that one server goes down, everything goes down with it. For a personal platform, that is a trade I will happily make to get my weekends back. And the day a service genuinely outgrows this setup, its schema can be lifted out and moved to a server of its own.

### Paranoid Database Security
Merging the servers did not mean merging the trust. Every service still gets its own locked room: each role can only enter its own schema, so Manager has no business reading Wallet's transactions, and PostgreSQL makes sure it can't. Then, I took the security model to a slightly paranoid extreme. 

The application services connect to PostgreSQL using heavily restricted database roles (`auth_service`, `manager_service`, `wallet_service`, `tools_service`). I explicitly **revoked `INSERT`, `UPDATE`, and `DELETE` permissions** from the tables. 

> **The Security Philosophy:** If a service is compromised, a malicious actor still cannot run arbitrary write queries or drop tables. 

Instead, all mutations are forced to route through tightly controlled, pre-compiled **PL/pgSQL stored procedures**. The application can only call specific execution paths. If it tries to write outside the lines, the database itself violently rejects it. The tables are created by a separate root role too, so the services don't even own the furniture.

The paranoia sends a bill, though. Logic now lives in two languages, and a PL/pgSQL function is a lot less fun to test and refactor than Go code. So every service's functions run integration tests against a real PostgreSQL.

### No ORM

There is no ORM anywhere in the stack. I have nothing against ORMs; they'd just be unemployed here. Every write is a PL/pgSQL function and most reads are a single query, so an ORM would only add a translator that turns my three-line query into thirty lines of SQL nobody asked for. I want to see exactly what hits the database, and keep the data processing sitting right next to the data.

### Deleting a User Without Foreign Keys

There are no foreign keys anywhere, not even inside a schema. I picked up the habit from a system where they simply didn't fit, and I kept it because I like every delete function listing exactly what it removes. A procedure could just as well delete the parent and let a foreign key take the children. Doing it by hand means the checking is my job, and I've missed a spot before.

Between schemas, it's more than habit. PostgreSQL would happily let Wallet's tables point at Auth's and cascade the delete for me. But then the two services are welded together, and Wallet's schema can't be lifted out to a server of its own without cutting that link first.

That leaves one awkward question: when I delete a user, who deletes their data? Each service cleans up its own, including things a cascade can't see, like published pages in storage, and the gateway runs the errand. It disables the account first, so the user is locked out immediately. Then it asks Manager, Wallet and Tools to purge everything that user owns, and only when all three report back does Auth delete the account itself. If one of them fails halfway, the user stays visible (and disabled) in the Console with a retry button, instead of becoming a ghost whose data nobody can find again.

### The Single-Tenant Constraint (Rest in Peace)

A previous version of this page proudly explained that the Auth schema hardcoded the user ID to `1`, physically guaranteeing that nobody else could ever exist in my system. That was by design. I was very smug about it.

Then I realized a portfolio CMS is a lot more useful when other people can use it too, so the constraint is gone. Auth now has real **role-based access control**: one administrator and any number of tenants, each granted only the apps they are allowed to open. Every Manager, Wallet and Tools row is tied to its owner, so one tenant can't go wandering through another's data. Tools goes one level deeper: access is granted per tool, so someone can have Folio without Stencil.

What did not change is the paranoia about who gets in. Open registration still doesn't exist. Every account is created by hand from the Console, starts with a temporary password that expires in 7 days, and must pick a new one on first login. No sign-up form, no verification overhead, no rogue accounts.

---

## The Presentation Layer

The client infrastructure consists of six distinct React applications. To mirror the backend's separation of concerns, the administrative tools are cleanly split by domain:

* **Console UI:** The identity and operations dashboard. It acts as the SSO hub, routing requests through the gateway to the Auth service to manage active login sessions, user accounts, app access, published notes, API keys, and the tokens AI assistants use. 
* **Manager UI:** The dedicated CMS dashboard. It handles the CRUD operations for the portfolio data once the gateway verifies the SSO session.
* **Wallet UI:** The expense-tracking dashboard: income, expenses, categories and totals. Built with zero floating-point precision loss on balance calculations, because money that rounds itself is a horror story.
* **Tools UI:** Folio, Stencil and Collate. Folio loads the note list once and caches note bodies in the browser by version, so opening a note I've already read never touches the backend. Stencil turns pasted data into SQL, JSON or whatever text I need through a pattern, and it runs entirely in the browser: the data never leaves the tab, only the saved patterns do. It started as a much smaller tool I made at work, where I kept writing the same query over and over with different values. Collate compares two texts or files, and it's the only tool here that doesn't ask who you are. It can do it in JavaScript, or with git's own diff code compiled to WebAssembly, because I could. [How that race went](https://adityapunmiya.com/blogs/diff).
* **Portfolio:** The Next.js site you are reading this on. It pulls its content through the gateway with an API key and serves prerendered pages, so visitors aren't left waiting on my backend. It also runs the chatbot below, because of course it does.
* **Folio:** A tiny Next.js site that shows published notes at `folio.adityapunmiya.com/<id>`. It never talks to my servers at all (details below). Its front page is a notepad that never talks to anyone (details further below).

All admin interfaces are built for speed: **React, Vite, and Bun**, with client-side routing by TanStack Router and server state cached by TanStack Query. The Manager, Wallet and Tools sidebars link to every other app you're allowed to open, read from the same project list the Console uses, so a new service shows up everywhere without me touching three codebases.

Did the frontend need splitting? Absolutely not. I had already split the backend, so the frontend got split out of sheer momentum. The real reason: I'm a backend engineer with a genuine CSS phobia, and four dashboards meant four rounds of exposure therapy. Most of them predate useful agentic coding, so every misaligned `div` was fought by hand.

And when a project isn't ready for the public, it points to a tiny construction page: plain HTML and about 2 KB of JavaScript, because not everything deserves a framework. Not even on a platform this over-engineered.

### Notes Even I Can't Read

Folio notes can be encrypted, and I mean properly: the encryption happens in the browser, before anything is sent. The server, the database and every backup only ever hold scrambled bytes, so if the whole platform leaked tomorrow, encrypted notes would leak as noise. Not even the administrator (me) can read them.

One vault password per user unlocks everything. It's stretched into a key with PBKDF2 and the notes are sealed with AES-256-GCM, both straight from the browser's built-in Web Crypto API, so there's no crypto library to trust. Each note's ciphertext is bound to that note's id, which means swapping ciphertext between notes fails loudly instead of quietly showing the wrong text. Changing the password is instant, because only the vault key gets re-wrapped, not every note. The vault locks itself after 15 minutes of inactivity, and even crash-recovery drafts are encrypted before they touch the browser's storage.

The catch is the whole point: forget the password and the notes are gone. There's a recovery key shown exactly once at setup, and after that, nobody (least of all me) can help.

### Publishing Without Touching My Servers

Plain notes can also be published as public, read-only pages. The obvious design would serve them from my own stack, which would put every random visitor on my smallest machine. So publishing takes a different road:

* The Tools service snapshots the note and uploads it to a **private Cloudflare R2 bucket**. Snapshot is the key word: the published page only changes when I click "update", so nobody reads half-finished edits.
* A separate Next.js site on Vercel reads that bucket with a **read-only key** and caches each note for as long as it likes. Readers hit Vercel's cache, and my servers never notice.
* When I update or unpublish, Tools pokes a revalidation endpoint and the cache drops that one note within seconds.
* Links are random UUIDs (deliberately not time-ordered ones) and survive unpublish and republish. Every page is `noindex`, and each note is also available as plain Markdown at `/<id>.md`, because AI agents deserve clean input too.

Encrypted notes can't be published (the server can't read them, which is rather the point), and publishing is a separate permission, so not everyone with Folio gets a megaphone.

### Letting the Robots In (Politely)

AI assistants can work with my notes too, over **MCP**. The gateway exposes a small MCP server with tools to search, list, read, create, edit, move and publish notes. It's only a translator: assistants speak MCP, the Tools service speaks gRPC, and the gateway turns one into the other, just like it does with REST for the websites. The Tools service still does the actual work, so quotas, limits and edit locks all still apply.

The server is built on a small MCP core that handles tokens, permissions, logging and errors, so the next app that wants one only brings its tools. Not even the Console needs a change: it asks the gateway which servers exist.

Politely, because no assistant gets the keys to the whole house. To connect one, I paste a server URL into it. It sends me to the Console to log in, and I tick exactly what it may do. I can also confine it to a few folders, and every connection comes with an expiry date, because I will absolutely forget it exists. All of this is standard **OAuth**, so any client that supports it can connect. For the ones that don't, I create a token by hand.

Anything I don't tick, such as publishing, might as well not exist: the assistant never even sees the option. If I'm in the middle of editing a note, it gets turned away until I'm done. Encrypted notes are off limits no matter what I tick, and when I revoke an assistant's access, its very next request hits a wall.

My portfolio has an MCP server too, but a very different one: public, read-only, and living on the website itself rather than the gateway. Anyone can paste `adityapunmiya.com/mcp` into their assistant, no account and no login, and it answers from the same cached data the pages render, with the same API key the website already uses. To the gateway, it's just the website asking. That keeps the rule simple: the gateway still lets nobody in without a key or a session, and the website stays the only public face. It can read, it can't send messages, and it knows nothing the site doesn't already show. (Hence the "Too lazy to scroll?" banner on top. I'm not judging.)

### A Notepad With No Backend

Every so often I need somewhere to dump a link, a snippet or a pasted wall of Markdown, and I'd end up on some random online notepad that renders who-knows-what from who-knows-where. So the Folio site's front page is now my own: type or paste plain text or Markdown and it renders as you type (Tiptap on ProseMirror). Anything that isn't plain formatting, like scripts, images or embeds, gets stripped on paste.

It has no backend, on purpose. The note lives in the browser's IndexedDB and never leaves the machine. Open it in several tabs and they all update as you type, over a `BroadcastChannel`. No account, no server, no database, and nothing for me to back up. The editor only loads on that page, so published notes stay as light as before.

Then I got tired of keeping that tab open, so there's a browser extension too. Click it (or press `Ctrl` + `Shift` + `.`) and a small popup grabs the current page's title, link and selected text, and lets you add a note. Clips wait in the extension until the notepad is open, then exactly one notepad tab appends them, saves them and confirms. Only then does the extension forget them, and the notepad ignores any clip it has already seen. Still no server. Everyone who installs it gets their own queue and their own notepad, and I see none of it.

---

## The Chatbot (Of Course There Is a Chatbot)

Apparently a portfolio now needs an AI that gushes about its owner, so the `/chat` page answers questions about me and shuts down everything else. Ask it about binary search and it will politely decline. I am not running a free coding assistant for the entire internet.

The route is refreshingly boring. The browser talks to a route on the Next.js site, and that route calls **Vercel AI Gateway** directly, streaming the reply back over a plain HTTP response with the **AI SDK**. No WebSockets to nurse and no event channel to keep alive. Chat traffic never touches my servers, except for one quick question to the gateway: has this visitor had enough?

Swapping the model takes a dropdown in Manager and zero deploys. The site re-reads the choice every minute, so the next question simply lands on the new model. The browser is never trusted to pick one, because the moment it can, somebody picks the most expensive model on the menu.

The chatbot itself gets no tools and no MCP, because the problem doesn't deserve them. Everything the model needs to know about me is small enough to hand over with every question, straight from the same cached data the site already renders.

Abuse runs into the same Redis limiter as everything else: 30 questions an hour per visitor, 300 an hour overall, and if Redis is down the chat refuses rather than running unmetered. Conversations are never saved on my side. Reload the page and it's gone.

---

## Bare-Metal Deployment

Kubernetes is the industry standard, and its control plane would be the busiest thing on my servers. I wanted something I can fully understand at 3 AM, so deployments are GitHub Actions, Podman and one small program of my own.

Currently, every service follows a standardized CI/CD workflow. When a deployment is triggered, the gateway and the four backend services have to pass their tests first, against a real Redis or PostgreSQL. Then GitHub Actions builds the image, pushes it to the GitHub Container Registry (GHCR), and asks the server to run it.

It can only ask. GitHub used to log in to my servers over SSH, which is a lot of power for something that swaps one container. Now a small program called [**SIDS**](https://github.com/Aditya-0011/SIDS) (the Sudden Image Deployment System) waits on each server that runs containers. Every request carries a short-lived token signed by GitHub, which says exactly which repository and workflow sent it. SIDS checks that against its own list, so the wallet repository can deploy the wallet and nothing else. GitHub holds no key to my servers.

You may notice there's no Docker on my servers. I use **Podman**.

Podman has no daemon idling in the background, and `systemd` looks after the containers like any other service. It also lets me be properly strict: containers get a read-only filesystem, every Linux capability dropped, and a hard memory ceiling. Images are tagged with the exact commit they came from, and a new container has to report that commit itself before it may stay. If it doesn't, SIDS puts the previous one back. If a machine reboots, systemd brings every container back without me logging in.

> **Why not Kubernetes, or Docker?** Kubernetes for a handful of containers is hiring a 400-person orchestra to play happy birthday. And Docker's daemon runs as root by default, while Podman has no daemon at all and runs every container as an ordinary user. If something ever breaks out of a container, it lands as a nobody, not as root.

The design gives every piece a machine of its own: one for the gateway, one for each backend service, one for PostgreSQL and one for Redis. They talk over a private network, so a runaway service can't starve its neighbors, and any of them can move without the others noticing.

**Backups:** they used to be a manual `pg_dump` before every major update. Had I ever restored one? No. Which made them Schrödinger's backups: perfectly fine and completely useless at the same time, until the day I opened the box. So I finally opened the box. The cat is fine.

Now a systemd timer does the remembering. Every night it dumps the database, encrypts the dump and uploads it to a private Cloudflare R2 bucket with **rclone**, which is basically `cp` for other people's computers. My PC uses it to pull down a copy every week, because one copy in somebody else's building is a plan with a single point of failure.

* **The server can't read its own backups.** It encrypts them with **age**, a small file encryption tool that works like a mailbox: anyone can drop a letter through the slot, but only the person with the key can open it. The server gets the slot (the public key); the private key never goes near it. The key is post-quantum too, in case someone is saving a copy of my grocery expenses for the day quantum computers arrive.
* **The server can't delete them early either.** A lock on the bucket refuses to delete or overwrite a backup for its first 29 days, even with the server's own credentials. Break into the server and you still can't take the backups down with it. After 30 days they delete themselves, which is more discipline than my downloads folder has ever shown.
* **A restore drill is one command.** It loads a backup into a throwaway PostgreSQL container, counts what came back and deletes the container. I run it by hand every few months, because the private key lives with me and not in a script.
* **Silence is an alert.** If 36 hours pass without a successful backup, I get an email. The classic way for backups to fail is quietly, months before you need one.

> **Why age, and not GPG or the others?** GPG can do this job, but it arrives with keyrings, trust levels and thirty years of options, and I wanted to encrypt one file, not adopt a lifestyle. `openssl enc` and rclone's built-in encryption use the same secret to lock and unlock, so the server would be holding the key to its own backups, which defeats the whole idea. age has one job, one short command and almost nothing to configure wrongly.

---

## Logging & Telemetry

For a long time, observability meant SSH and `journalctl`. That works right up until the question is "what happened at 3 AM?" and the answer is scattered across machines.

Now a small **Grafana Alloy** agent runs next to every service and ships everything to **Grafana Cloud**. Nothing stores metrics or logs on my own hardware, so I don't need a second database just to watch the first one.

* **Metrics:** The gateway counts every request by route and status, and every gRPC service records its calls, error codes and latency through one shared interceptor. The metrics endpoints listen on localhost only, so nobody on the internet can read them.
* **Logs:** Container logs still flow into the system journal; Alloy just picks them up from there, parses the JSON and ships them. Labels stay low-cardinality: never a user ID, an IP or a raw path.
* **Database:** PostgreSQL reports per-query timings via `pg_stat_statements`, with every value replaced by a placeholder. The collector that would ship real query samples stays off, because "send my users' emails to a third party" is not an observability strategy.
* **From the outside:** Synthetic checks hit the public sites and APIs from Grafana's own probes every few minutes. They catch what internal metrics can't, like DNS breaking or a TLS certificate quietly expiring.

Alerts go to my inbox for the things that actually matter: a service down, errors spiking, a disk filling up, a certificate running out, a backup that never happened. For the first month they didn't go anywhere at all, because [I had left them switched off](https://adityapunmiya.com/blogs/servers#the-alarm-that-was-asleep). It was a very peaceful month.

---

## Future Roadmap & System Evolution

The platform works, which is exactly when I should stop touching it. I won't. Next up is making it harder to break:

* **Deployments Without Downtime:** Right now SIDS stops the old container before it starts the new one, so every deployment comes with a few seconds of silence. Next, the new version will have to prove itself while the old one is still working, like a very short and very awkward handover.
* **Distributed Resilience Patterns:** Timeouts based on real P95 latency instead of my gut feeling, circuit breakers, and retry budgets, so one struggling service doesn't get retried to death by its friends.

---

## Would I Recommend This Setup?

No. Not unless you have Google- or GitHub-level traffic, or a hard requirement to isolate parts of your system. For almost everyone else, one well-structured application is faster to build, cheaper to run, and won't page you at 3 AM because a service you forgot existed lost its token.

If I outgrew that, I would grow in steps: first a few services talking REST, with separate schemas in one database. Only then gRPC and separate databases, and only where the numbers prove they're needed. This platform sprinted up the staircase on purpose, because the whole point was to find out what's waiting at the top. Spoiler: a lot of YAML.

---

## The Source Code

The architecture is entirely open-source. You can explore the exact implementations, gRPC contracts, and deployment setups across the cluster repositories:

**Infrastructure & Contracts**
* [`infra-common`](https://github.com/Aditya-0011/infra-common) - The centralized Protocol Buffer contracts, generated Go/C# structs, and shared middleware.
* [`gateway`](https://github.com/Aditya-0011/gateway) - The Fiber-based API perimeter, rate limiter, gRPC translator, and MCP server.
* [`SIDS`](https://github.com/Aditya-0011/SIDS) - The deployment tool that swaps containers on request and puts the old one back when the new one misbehaves (C# / .NET).

**Backend Microservices**
* [`auth-service`](https://github.com/Aditya-0011/auth-service) - The identity provider, SSO hub, and manager of API keys and access tokens (Go).
* [`manager-service`](https://github.com/Aditya-0011/manager-service) - The headless CMS backend powering the portfolio data (Go).
* [`wallet-service`](https://github.com/Aditya-0011/wallet-service) - The personal expense tracker backend (C# / .NET).
* [`tools-service`](https://github.com/Aditya-0011/tools-service) - The personal toolbox backend for markdown notes and data templates (Go).

**Client Applications**
* [`portfolio`](https://github.com/Aditya-0011/portfolio) - The source code for this exact Next.js portfolio website.
* [`console-ui`](https://github.com/Aditya-0011/console-ui) - The identity and systems operations dashboard.
* [`manager-ui`](https://github.com/Aditya-0011/manager-ui) - The dedicated CMS content dashboard.
* [`wallet-ui`](https://github.com/Aditya-0011/wallet-ui) - The expense-tracking dashboard.
* [`tools-ui`](https://github.com/Aditya-0011/tools-ui) - The personal toolbox dashboard for notes and data templates, plus a public tool that compares texts and files.
* [`folio`](https://github.com/Aditya-0011/folio) - The public notes site, a browser-only notepad, and its browser extension (Next.js).
* [`construction`](https://github.com/Aditya-0011/construction) - The deliberately tiny page for anything still being built.
