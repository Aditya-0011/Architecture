# All That for a Tie

I took the part of git that compares files, which is written in C, and made it run in a browser tab. Then I raced it against a JavaScript package that takes one line to install.

It was a tie.

![Two texts go to either JavaScript or git's own code, both in the browser, and come out as the same kind of result](diagram.svg)

This is the story of why I did it anyway, the one race that wasn't close, and the public page where you can check that I'm not making it up.

---

## Spot the Difference

AI assistants can [edit my notes](https://adityapunmiya.com/blogs/assistants#hands-off-im-typing). The old text is saved before they do, so I can always put it back. But first I need to know what they changed, and staring at two nearly identical notes until one of them blinks is not a feature.

Git solved this long ago: removed lines in red, added lines in green. It's called a **diff**, and I wanted one for my notes.

The sensible way took no time at all. There's a well-known JavaScript package for it. I installed it, it worked, and a sensible person would have closed the laptop.

---

## Looking for Trouble

I had been wanting to play with **WebAssembly**. It lets a browser run code written in languages like C and Rust, at close to full speed. People use it to put video editors and entire games in a tab. I had two pieces of text and a dream.

I did have one respectable excuse. When a long text had changed almost everywhere, the JavaScript package took so long that I had to make it give up. The rest was curiosity wearing a tie.

So I needed a language. I had two rules: it should bring as little baggage as possible, and I should learn something on the way.

### Bring Your Own Garbage Collector

I already write **.NET** (for [my wallet](https://adityapunmiya.com/blogs/wallet#why-c-and-not-the-others)) and **Go** (for [nearly everything else](https://adityapunmiya.com/blogs/manager#rewriting-it-in-go)), so I started there. They have the same problem. Both clean up memory for you while your program runs, using a garbage collector, and in a browser that collector has to come along for the ride. That's a moving truck to deliver an envelope.

Browsers do have a garbage collector of their own these days, and WebAssembly programs are allowed to borrow it. Go can't. [The people who work on Go have discussed it](https://github.com/golang/go/issues/63904), and the browser's version doesn't fit the way Go uses memory. Supporting it would be nearly as much work as writing a second compiler. I wanted to compare two notes, so I didn't volunteer.

.NET came closer. There's an experimental compiler from the .NET team, `Microsoft.DotNet.ILCompiler.LLVM`, that would have given me what I wanted. It's also still being built, and its API keeps changing underneath anyone who uses it. I have enough things that break on their own. If it has settled down by .NET 12, I'll be back.

There was a third-party package that would have done the whole job for me, too. But you don't learn sorting by putting `.sort()` after an array.

**Rust** has no garbage collector and is everybody's favorite for this. It also meant installing a whole new set of tools, for a language I don't write.

That's when I had what I described at the time as a wild idea. Why write a diff at all, when the one everybody already trusts is sitting right there, in C?

---

## Git Into My Browser

It's not all of git. The part that compares text is a small library called **xdiff**, and it knows nothing about commits, branches or whose fault it is. Two texts go in, and a list of changed lines comes out.

I didn't change a single line of it. The work was in everything around it:

* **Pretending to be a computer.** C expects a system underneath it that hands out memory and copies things around. A browser tab has nothing of the sort. So there's a file of about a hundred lines that plays the part. It won't win any awards, but xdiff hasn't noticed.
* **Taking out the garbage.** C has no garbage collector, it has trust issues. Mine are solved the lazy way: before each comparison, everything from the last one is thrown out at once.
* **A translator.** Another short file takes the text from JavaScript, hands it to git's code, and brings back the line numbers.

The result is 21 KB. The [diagram of my whole platform](https://adityapunmiya.com/blogs/architecture) is more than twice that, and all it does is sit there.

### Words Are Just Short Lines

Git's code compares lines. I also wanted to see which *words* changed inside a line, and it has no idea what a word is.

So I lie to it. I put every word on a line of its own and ask again. It compares them perfectly and has never asked why the file is so tall.

### Trust, but Diff

"Looks right to me" isn't good enough for something whose only job is spotting mistakes. So a script makes up thousands of random texts, vandalizes them, and compares my version's answers with the real `git diff` on my computer.

After 12,000 texts, I had a diff of the diffs, and it was empty.

---

## The Race

Both engines ran in Chrome, on my computer, on texts of 20,000 lines.

![Changing every other line takes both about 9 milliseconds, but shuffling the lines takes JavaScript 10.5 seconds and git's code 35 milliseconds](race.svg)

With every other line changed, both took about 9 milliseconds. A handful of edits, or every single line rewritten: same difference. JavaScript in a modern browser is ridiculously fast, and my clever version loses some of its lead copying the text in and the answer out.

Then I shuffled the lines, so everything was still there and nothing was where I'd left it. Like my desk.

JavaScript needed ten and a half seconds. Git's code needed 35 milliseconds, which is about 300 times faster. (If you try this on the page below, JavaScript gives up after three seconds. I put that limit there for everybody's sake.)

That isn't because C is magic. The JavaScript package looks for the *shortest* possible list of changes, and in a mess like that it will look for a very long time. Git's code notices when the search is going nowhere and settles for a good answer. JavaScript is a perfectionist. Git has seen what people do to files, and just wants to go home.

I don't shuffle my notes. But tell an assistant to "reorganize this" and you'll get surprisingly close.

### One Letter, Twice the Time

Then I tried the smallest thing I could think of. I typed "applebee" on one side and "applebees" on the other. JavaScript took 0.6 milliseconds. Git's code took 1.2.

Beaten by a single letter, and at half the speed. So I looked at where the time was going, and almost none of it was spent comparing. Both engines start fresh for every comparison, and what I had measured was the two of them getting out of bed. Once they're awake, either one finds that extra "s" in less than a hundredth of a millisecond.

Git's code just has a longer morning routine. The text has to be packed into bytes, carried into its own memory, and the answer carried back out. For 20,000 lines you'd never notice. For one letter, the moving truck is back.

### More Bits, Less Speed

WebAssembly comes in 32-bit and 64-bit. I can't remember the last time I saw a 32-bit computer, so I asked the obvious question: why on earth would I pick that one?

So I tried the 64-bit version. It was slower, it used about half as much memory again, and one of the places I ran it refused to open it at all.

It turns out the number isn't about your processor. It only says how much memory the code can point at, and 32-bit stops at 4 GB. Because it can't point any further than that, the browser gets to skip a safety check every time it touches memory. And if your two texts don't fit in 4 GB, you don't need a diff. You need an archaeologist.

---

## The Door Without a Lock

By now I had two engines doing the same job, and no intention of keeping that to myself. So there's a page called [Collate](https://tools.adityapunmiya.com/collate). Give it two texts or two files, and it shows you what's different.

You can pick the engine, JavaScript or WebAssembly, and it shows how long yours just took. I could say that's for transparency. It's for showing off.

It's also the only tool on my platform that doesn't ask who you are. Everything else sits behind [a login nobody can sign up for](https://adityapunmiya.com/blogs/login). This one has nothing to guard: the comparing happens in your browser, and your text is never sent to me. Your secrets are safe, mostly because I never get to hear them.

### First Byte Wins

For files, I wanted a quick answer first: are these two the same, yes or no? My plan was to make a fingerprint of each file, called a hash, and compare the fingerprints. It sounded very professional.

But to take a fingerprint, you have to read the whole file. Both of them, every time. If you're reading them anyway, you can compare as you go and stop at the first byte that doesn't match. And if the sizes are different, you don't have to read anything.

A hash is great when two files are far apart. Mine were sitting next to each other in the same tab. They could just talk.

---

## Would I Do It Again?

* **A diff for my notes:** yes. Letting assistants edit is much more relaxing when I can see what they did.
* **The JavaScript package first:** yes. It took minutes, and I needed somebody to race.
* **Git's code in a browser:** yes, and not for the speed. On a good day it's a tie, on a bad day it's 300 times faster, and on every day I now know how WebAssembly works. That last one was the point.
* **.NET for this:** not yet. When its new compiler stops moving, I'd happily do this whole thing a second time.
* **Writing my own diff:** no. Git's has been tested by everybody who ever broke a build and needed to know who to blame.
* **The 64-bit version:** no. Bigger number, worse result.
* **A public tool on a private platform:** yes, as long as the work happens in the visitor's browser and there's nothing on my side worth breaking into.
