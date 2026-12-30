# Please Don't Forget This Password

I have a notes app called Folio. If you encrypt a note in it, nobody else can read that note: not the server, not somebody who steals the database, and not me, the person who runs the whole thing.

This also means that if you forget your password, the most useful thing I can offer is sympathy.

![The note is encrypted in the browser, and only scrambled text reaches the server](diagram.svg)

This is how that works, how the same app also publishes notes to the whole internet, what surprised me, and what I'd do again.

---

## Why Another Notes App

I wanted one place to keep Markdown files and read them properly rendered, from any computer, behind the login I already had. That's it.

Google Drive could have done it, but then I'd have to sign in to my Google account on every computer where I want to read a note. That's my email, my photos and every file I own, all opened up to look at one list. If I forget to sign out, the list is the least of my problems. My own login knows nothing about my email or my photos, and it [signs itself out](https://adityapunmiya.com/blogs/login#whats-in-the-cookie) after 15 quiet minutes.

Notion and the others have the opposite problem: they can do everything. Databases, calendars, templates, dashboards, and somewhere underneath, a note. Drive isn't much better. I'd use about five percent of any of them and spend the rest of my time closing panels.

So I made a list of what I really use, and built only that: write, read, folders, search by title. Encryption, sharing and searching inside the notes came later, when I missed them. It was also a good excuse to test my platform's [big promise](https://adityapunmiya.com/blogs/manager#logging-in-twice), that adding a new service is cheap.

The first question was where the notes should live. My list was long: Vercel's storage, Cloudflare R2, Oracle's object storage, MongoDB. They all lost to the boring answer, the [PostgreSQL](https://adityapunmiya.com/blogs/database) that was already running. Notes are text, text is small, and the storage I already look after beats a new one I'd have to learn to look after.

Folders don't really exist. Each note just remembers a path, like `work/ideas`, and the app draws folders from that. Moving a folder means rewriting the path on every note in it, in one go. An empty folder disappears, which I've decided is tidy.

### One Editor at a Time

I use more than one computer, and I didn't want to open a note on the second one, save, and wipe out what I had written on the first.

So opening a note for editing takes a lock on it. The lock lasts two minutes and the editor keeps renewing it. If a laptop dies in the middle of a sentence, the lock simply runs out. Any other tab or computer sees that the note is being edited and where, and has to choose to take over. If it does, the first editor is told, and its text stays on the screen.

Two people typing in the same note, Google Docs style, would have been far more impressive. It would also have been far more work, for an app whose busiest user is me on a different laptop.

---

## Encrypting a Note

The idea started as a password prompt on certain notes. But if the server can read a note and only *asks* for a password first, that's a curtain, not a lock. So the encryption happens in your browser, before anything is sent, and the password never leaves it.

The browser already has everything needed built in. It turns the password into a key with PBKDF2, 600,000 rounds of it, so that guessing is slow. It locks the text with AES-256-GCM, which also notices if anybody changed a single byte. I didn't have to add a crypto library, or worse, write one.

### One Key to Lock Them All

Your password doesn't encrypt your notes. It encrypts a key, and the key encrypts your notes.

![The password and the recovery key each open the vault key, and the vault key opens every note](keys.svg)

That sounds like an extra step for nothing until you change your password. With the extra key, only that one small key has to be locked again, and it's instant. Without it, the browser would have to download, unlock, lock and upload every note you have, and hope the Wi-Fi survives.

It also allows a second way in. When you turn encryption on, you get a recovery key, shown once. It opens the same vault key, so it can set a new password if you forget the old one. Encryption isn't switched on until you tick a box saying you've saved it. I can't check whether you really did. I can only look at you sternly through a checkbox.

There's one thing a new password doesn't fix. The key underneath stays the same. Somebody with your *old* password and an *old* copy of the database could still open the notes in that copy.

### Small Print That Matters

* **Each note is tied to its own ID.** If somebody swapped the scrambled text of two notes in the database, both would refuse to open instead of showing you the wrong one.
* **It locks itself.** After 15 minutes without a click or a key press, the browser throws the key away. Unsaved text is kept as a draft, and the draft is encrypted too.
* **Titles aren't encrypted.** The list and the search need them. "Gift ideas" is fine as a title. The gift itself should go inside. The other side of that: search looks inside plain notes, but an encrypted one can only be found by its title.
* **You're still trusting my code.** The page doing the encryption comes from me. What I can't do is read notes that are already stored.

---

## Then I Made Them Public

Not the encrypted ones. But sometimes a note is worth sharing, and the obvious way is to let my server show it to anybody with the link. My server is small, and I'd rather not introduce it to the entire internet.

![Publishing copies the note to storage, and readers never touch my server](publish.svg)

So publishing makes a copy. The note goes to a storage bucket on Cloudflare R2, and a separate little website on Vercel shows it. Vercel remembers the page after the first visit, so a thousand readers cost my server exactly nothing. The copy only changes when I press "update", so nobody gets to read half a sentence.

My first plan was simpler: make the bucket public and read from it directly. Cloudflare wanted to run my domain's DNS before it would put my own address on that bucket, and my DNS lives somewhere else. So the bucket stayed private and the website reads it with a key that can't write. It's one of those times when the inconvenient answer was also the better one.

Links are random and permanent. Search engines are asked to stay away. And an encrypted note can't be published at all, because the server would have to read it first, and we've been over that.

### The Case of the Missing Line Break

One day a `<br>` in a published note simply wasn't there. No error, no line break, nothing.

It wasn't a bug. It was my own rule. A published note is a page that strangers open, and if notes could contain any HTML, a note could contain a script. So all HTML gets dropped, and `<br>`, the most harmless tag ever invented, goes with it. I had built a security feature and then been surprised when it worked.

---

## No Robots in the Vault

AI assistants can [read and write my notes](https://adityapunmiya.com/blogs/assistants), if I let them. When I added that, the tempting extra was letting them handle encrypted notes too.

That would have meant either giving them the key, which defeats the purpose, or building a second version of the encryption on the server, in another language, that had to match the first one perfectly forever. I didn't want another piece of cryptography to look after. So they only get the plain notes, where I can [see exactly what they changed](https://adityapunmiya.com/blogs/diff) and put it back. The encrypted ones stay between you and your browser.

---

## Would I Do It Again?

* **Building my own instead of using Notion or Drive:** yes. It does less, and that's the feature.
* **Notes in PostgreSQL:** yes. It was already there, and one set of backups covers everything.
* **Locking a note while it's edited:** yes. Editing together is a different app, and I don't want to build that one.
* **Encrypting in the browser:** yes. Any other way would have been a curtain.
* **A key behind the password:** yes, always. Changing a password should never mean touching all the data.
* **Publishing through a separate site:** yes. My server has never met a single reader.
* **Dropping all HTML:** yes, although I owe `<br>` an apology.
