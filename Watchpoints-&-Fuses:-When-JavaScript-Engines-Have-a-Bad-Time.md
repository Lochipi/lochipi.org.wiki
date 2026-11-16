How JSC and SpiderMonkey notice the world changed and throw away your optimized code.

## Intro
I believe in sharing knowledge out there, and for those who are really interested in engines, it would help as it has for me, for those who made it available.

OK! I came across scenarios where I had to throw away optimized code for a slow path just to secure it and prevent bad actors.
This post is about the machinery underneath the "throw away the optimized version and go slow" decision. Watchpoints in JavaScriptCore (JSC, the engine in Safari/WebKit) and fuses in SpiderMonkey (Firefox). 

I'll use a SpiderMonkey patch I landed as a case study, then walk through JSC's equivalent machinery in depth, and finish with some experiments that you can also try.ur own machine — including the numbers from my runs.

All file references are to recent main branches of [WebKit](https://github.com/WebKit/WebKit) and [Firefox's mozilla-central](https://github.com/mozilla-firefox/firefox) at the time I'm writing this blog.

## What is a Watchpoint, and what is a Fuse?

Well, just as it sounds; and they both solves the fundamental problem; **how do you let the JIT make fast assumptions without those assumptions becoming unsound?** - but now with different architectures.

**Watchpoint** - we can think of it as a contract between the JIT and the engine. The JIT would specialize the code based on an assumption, and if that assumption becomes false, the watchpoint would now come in and invalidate it immediately. 


**Fuse** - the same idea, but this is expressed somehow differently. Instead of a two-way object that fires and kills dependents, a fuse is a one-bit flag that says "is this optimization still valid?" JIT code checks the fuse at a guard point; when the fuse pops, dependent code bails out.