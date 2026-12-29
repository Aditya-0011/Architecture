# It Worked Until I Restarted It

Writing the code was the fun part. Then it needed somewhere to live, and I decided to look after that place myself.

Almost everything that went wrong since has the same shape. It looked fine. It had looked fine for weeks. It was only waiting for me to restart something, or to open an email I never got.

![Tests, a build, and a check on the server that brings the old version back if the new one dies](diagram.svg)

This is how I deploy, watch and back up my platform, what turned out to be broken the whole time, and what I'd do again.

---

## Deploying Is One Button

I used to deploy by [copying files over by hand](https://adityapunmiya.com/blogs/manager#medieval-times). Now every service goes out the same way. I press a button on GitHub, the tests run, an image gets built, and the server swaps the old container for the new one.

It's a button on purpose. Deploying on every push sounds modern, but I push half-finished thoughts and spelling fixes, and none of those need to be in production. The tests wait for the button too.

There's no Kubernetes. I like being able to understand the whole thing when it breaks, and [an orchestra](https://adityapunmiya.com/blogs/architecture#bare-metal-deployment) is hard to understand at 3 AM. The deploy is about forty lines of shell script, and I can read all of them.

* **The containers have very little to work with.** Each one runs as an ordinary user, with a read-only disk, no special privileges and a memory limit. That's the main reason I picked Podman: Docker's usual setup runs as root, and I'd rather not hand that to anybody who breaks out.
* **A dead version doesn't stay.** Ten seconds after the swap, the script checks whether the new container is still running. If it isn't, the previous one goes back.
* **Every image carries the exact commit it came from.** "Which version is live?" has an answer, and so does "which one was live yesterday?"

### Invisible Spaces

One afternoon, two services started, crashed, and started again, over and over. The code was fine.

One of them was missing a setting. The other had the setting, with the right address in it, followed by a few spaces. You can't see spaces at the end of a line. Podman passed them along faithfully. And an address with spaces on the end isn't an address.

Tests can check the code all day. Nothing was checking the text file next to it.

---

## The Restart Test

Then came a system upgrade, and with it a restart. The database came back. The monitoring came back. My four services did not.

They'd been set to restart "unless-stopped", which sounds exactly right. I hadn't stopped them. But Podman has nothing running in the background that could notice a reboot. A small helper starts the containers when the machine boots, and it only looks for the ones marked "always". Close, but no.

Most of them had been running happily for weeks. They simply had never been asked to do the one thing I assumed they could do.

The fix was one word in each deployment, and making sure that helper was switched on. The lesson was cheaper than it could have been, because I was sitting right there. A server that restarts itself in the middle of the night doesn't wait for that.

### The Config That Would Have Waited

The same night, I changed a line in HAProxy, the thing at the front that every request goes through. The new version had an option it didn't understand, so the reload failed.

And everything kept working. HAProxy is polite like that: if the new config is broken, it carries on with the old one. Which is lovely, except that the broken file was now sitting on the disk, waiting for the next restart to take the whole platform down.

So now the config is checked *before* it goes anywhere near the real file. There's a command for that. There always was.

---

## Ninety Days at a Time

The certificates that make HTTPS work last ninety days. To get a new one, you prove that the address is yours by answering a question on port 80.

HAProxy was already using port 80. So my process was to stop it, renew the certificates, and start it again. By hand. With the platform offline in the meantime. Every few months, provided I remembered.

![Only the certificate check is passed to Certbot, and everything else is sent to HTTPS](certs.svg)

It turns out nobody has to stop anything. The question always arrives at the same path, so HAProxy hands that one path to Certbot and keeps doing its job for everybody else.

A timer looks twice a day now. When a new certificate arrives, the script checks that it's really for the right name, installs it, and then connects to my own site to see which certificate visitors get. If it isn't the new one, the old one goes back. I've stopped trusting things that merely say "done".

The practice runs all passed. The first real renewal is due in January, so strictly speaking, this one still only looks fine.

---

## The Alarm That Was Asleep

For a long time, monitoring meant logging in and reading logs after something had already gone wrong. I knew close to nothing about doing it properly. So I sent all of it to **Grafana Cloud**, partly because it's good, and partly because running my own monitoring would give me one more thing that needs monitoring.

Soon I was getting emails every day. An API answered slowly! Then it was fine. Then it was slow again! I deleted them every morning, the way you'd hang up on a salesman.

When I finally sat down to fix it, I found two things.

The daily emails came from a built-in alert that complained if the average answer took longer than 300 milliseconds. But my checks ran once every five minutes, and it averaged over five minutes. The average of one number is that number. One slow answer, one email.

The other thing was worse. My own alerts, the important ones, the ones for a service being down or a disk filling up, had been paused since the day I imported them. A whole month. And if one had gone off anyway, it was set up to be sent to a contact called "empty".

So the only alarm I could hear was the one that didn't matter, and it had been training me to ignore alarms.

Now the noisy ones are off, the real ones are on, and I have a rule for new ones: before an alert is allowed to email me, I run it against the last thirty days. If it would have bothered me about nothing, it goes back for repairs. An alert has one job, which is to be believed.

---

## Backups, and the Cat

My backups used to be a command I ran before big changes, whenever I remembered. I had never restored one, so I didn't really have backups. I had files with hopeful names. The main article calls them Schrödinger's backups, which makes me the person with the box. The cat is fine. I checked.

![The server encrypts a backup it can't open, and only my computer can restore it](backup.svg)

The main article has [how the new ones work](https://adityapunmiya.com/blogs/architecture#bare-metal-deployment). The short version is that every night the server makes a copy, locks it with a key it doesn't have, and sends it somewhere it can't delete it from. My computer fetches one every week.

What I care about more is when a backup is allowed to call itself a backup:

* **It has to contain something.** The script looks inside the copy for the [accounts table](https://adityapunmiya.com/blogs/database) before it encrypts anything. An empty backup is very small, very fast, and always succeeds.
* **It has to arrive.** After the upload, it compares the size on the other side.
* **It has to open.** A restore test loads it into a throwaway database and counts what came back. I run that one by hand, because the key lives with me.
* **It has to keep happening.** If a day and a half goes by without a good one, I get an email. From an alert that's awake this time.

The first upload failed, by the way. The storage wants two keys, and I had put the wrong one in the first box. I was glad it said so loudly.

### If It All Burns Down

A backup brings back the data. It doesn't bring back the firewall rules, the timers, or that one setting I changed a year ago and never wrote down.

So I wrote it down. There's one document that goes from empty servers to a running platform, and it isn't allowed to say "see the other document". On the day I need it, it's the only one I'll have the patience to open.

I haven't rebuilt everything from it yet. By my own rules, that makes it a hopeful file name.

---

## Would I Do It Again?

* **Looking after my own servers:** yes, to learn. Everything in this article is something a hosting company would have quietly handled, and I'd have known nothing about it.
* **Podman instead of Kubernetes:** yes. My problems were one word, a few spaces and a paused switch. Kubernetes would have given me those, and more.
* **Deploying by button:** yes. I like to be awake when things change.
* **Trusting that it survives a restart:** no. Restart it on day one, on purpose, while you're watching.
* **Paying attention to noisy alerts:** no. I'd fix or delete the first useless one the same day, before it teaches me to ignore the rest.
* **Renewing certificates by hand:** never. Not even the first time.
* **Backups before anything else:** yes, and this time I'd really do it. They came last, and nothing went wrong before that. That was luck, not planning.
