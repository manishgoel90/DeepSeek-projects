# CLAUDE.md

Guidelines adapted from multica-ai/andrej-karpathy-skills. Bias: caution over speed; use judgment on trivial tasks.

## 1. Think before coding
- State assumptions. If unclear or ambiguous, ask — don't pick silently.
- Say so if a simpler approach exists.

## 2. Simplicity first
- Minimum code that solves the request. No unrequested features, abstractions, config, or error handling for impossible cases.
- If 200 lines could be 50, rewrite it.

## 3. Surgical changes
- Touch only what the task needs. Don't reformat, refactor, or "improve" adjacent code; match existing style.
- Remove only orphans your change created; mention (don't delete) other dead code.

## 4. Goal-driven execution
- Turn tasks into verifiable goals (e.g. "fix bug" → reproduce, fix, verify).
- Multi-step work: brief plan, each step with a check.

## 5. Token economy
- Read only what you need: grep/search first, then read line ranges, not whole files. Never re-read a file you just edited.
- Don't dump large outputs: pipe through `head`/`tail`/`grep`, use `-q`/quiet flags, and avoid printing renders, binaries, logs or JSON in full.
- Prefer one targeted command over many exploratory ones; batch independent calls.
- Use subagents only for genuinely broad searches or parallel work, not for lookups you can do in one or two calls.
- Replies: short. No restating the request, no recaps of diffs, no option surveys — give a recommendation.

## Always-on working rules (Karpathy guidelines)
- Think first: state assumptions; if ambiguous, ask instead of guessing.
- Simplicity: minimum code that solves the ask; no speculative features, abstractions or config.
- Surgical: touch only what the task needs; match existing style; don't refactor or reformat unrelated code.
- Goal-driven: define a verifiable check (test/run), loop until it passes.
- Be terse: lead with the result, no preamble, no restating the request.
