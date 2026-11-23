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

## A translator with four speeds

As you may already know, JavaScript engines also recompile your code over and over, growing more aggressive each time as they run it.

JSC has four tiers of execution:

- **LLInt (Low Level Interpreter)** - this reads bytecode and executes it one instruction at a time.
- **Baseline JIT** - Compiles each bytecode instruction into a simple machine-code stub. It's like memorizing it, and saying it wothout looking.
- **DFG JIT ("Data Flow Graph")** - Watches what values actually flowed through your code, and then optimizes it based on observatoins.
- **FTL JIT ("Faster Than Light")** - A high-throughput optimizing compiler producing the fastest code, at the highest compile cost.

SpiderMonkey runs the same ladder with different names: **interpreter** → **Baseline** → **WarpMonkey** (replaces the former IonMonkey, its top optimizing tier).

I think the rule here is:
> the higher the tier, the more the engine guesses. FTL boldly assumes things like "this array only ever holds small integers" or "Array.prototype.join is the original built-in function."

Now, the guess that turns out wrong is incorrect, and the machine would silently produces wrong results. So, every guess must be attached with a tripwire to it, and when the world changes, the code that bet on the old world is thrown away before it can run again.

Fallback is always safe: the interpreter gues nothing and Baseline only uses lightweight [inline caches](https://firefox-source-docs.mozilla.org/js/cacheir.html), so they can run correctly in any world. Deoptimization is just a controlled retreat.

## The contract

Every engine solves all this with contracts; 

1. **the compiler would ask permission**. before betting on a valye, it checks a flag: "I'm I still allowed to believe this?" if yes, it installs a tripwire recording the dependancy.
2. **the engine then records it**. A tripwire box, per assumption.
3. **the mutator pulls the alarm**. So now the moment anyone does the forbidden thing, like changing the value, tampers with the prototype, or freezes the object, the engine fires every tripwire registered on it, and all dependent optimized code is discarded (jettison in JSC, invalidated in SpiderMonkey) before it runs again.

## JSC: anatomy of a watchpoint

The definitions and everything about watchpoints lives in this file [`Source/JavaScriptCore/bytecode/Watchpoint.h`](https://searchfox.org/wubkat/source/Source/JavaScriptCore/bytecode/Watchpoint.h). A WatchpointSet is essentially a "watchpoint box" that holds a list of watchers that tracks its lifecycle through three states:

```cpp
// Make sure that the state can be represented in 2 bits.
enum WatchpointState : uint8_t {
    ClearWatchpoint = 0, // Valid state, no JIT code is watching yet
    IsWatched = 1,       // Our JIT code now depends on this assumption
    IsInvalidated = 2    // Assumption broke; dependent code is thrown away
};

```

The trip is one way, I think, and once it's invalidated, it can't be reversed. I think this is deliberate, and an assumption that broke once is assumed capable of breaking again, so the engine woudl stop betting on it.

See this;

```cpp
template <typename T>
void fireAll(VM& vm, T& fireDetails)
{
    if (m_state != IsWatched) [[likely]]
        return;
    fireAllSlow(vm, fireDetails);
}
```
Let's think of `fireAll` like pulling a fire alarm in an empty building. Every object shape (Structure) in your program has an alarm box mounted on the wall, and whenever an object changes shape (like adding `obj.x = 1`), the engine pulls the lever(`fireAll`).
In a typical app, thousands of objects get mutated while the JIT compiler only optimizes a tiny, hot fraction of your code. That means 99% of the time, nobody is actually listening to that alarm (`m_state` is `ClearWatchpoint`, not `IsWatched`).
Because `fireAll` checks if (`m_state != IsWatched) [[likely]] return`; right at the top, pulling an unwired alarm costs a single CPU branch, and no linked-list walks, no memory allocations, no code thrown away, it immediately returns without waking up the fire department (which is, `fireAllSlow`).
`[[likely]]` just tells the CPU's branch predictor to bet that the building is empty, making the common case nearly free.