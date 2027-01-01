# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

* State your assumptions explicitly. If uncertain, ask.
* If multiple interpretations exist, present them - don't pick silently.
* If a simpler approach exists, say so. Push back when warranted.
* If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

* No features beyond what was asked.
* No abstractions for single-use code.
* No "flexibility" or "configurability" that wasn't requested.
* No error handling for impossible scenarios.
* If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

* Don't "improve" adjacent code, comments, or formatting.
* Don't refactor things that aren't broken.
* Match existing style, even if you'd do it differently.
* If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:

* Remove imports/variables/functions that YOUR changes made unused.
* Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

* "Add validation" → "Write tests for invalid inputs, then make them pass"
* "Fix the bug" → "Write a test that reproduces it, then make it pass"
* "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Coding Style: Muratori, Blow, Carmack

**Simple, direct code that does no needless work. Know what it costs.**

Structure:

* Write the concrete case first. Extract shared code only when a second real use exists.
* Keep code used once inline, in the order it runs. Long functions with commented sections are fine.
* When a block gets unwieldy, pull out pure functions: inputs as parameters, no hidden state.
* Plain data and functions. No class hierarchies, and no layers that only pass calls along.
* No new dependency without asking. Each one is code we don't control.

Memory:

* Allocate at startup, not in the frame loop. Reuse buffers.
* Group memory by lifetime: permanent, per step, scratch. Free or reuse each group as a whole.
* Use an arena (one block plus an offset) when many things share a lifetime. Fixed-size data needs only fixed offsets,
  like the state buffer in `lib.blood`. Don't build an arena library without a real need.
* Change big grids in place. Don't copy them to keep a function pure.

Performance:

* Don't add needless work: no repeated calculations, copies or allocations in hot loops.
* Choose the data layout for how the loop reads it.
* Measure before and after hand-tuning, and only tune what the numbers show is slow.
* Watch the worst frame, not just the average. Keep timings visible in the debug menu.

Changing code:

* For a risky rewrite, build the new version beside the old one, compare results and speed, then delete the loser.
* Assert what must be true while developing, and fail where the mistake is.

These apply to new code and code being changed anyway. Section 3 still holds: don't rewrite working code for style.

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

@WORK_ALREADY_DONE.md
@AGENTS.md
