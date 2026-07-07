---
name: recover
description: When something goes wrong during a build, diagnose what type of failure it is before deciding how to respond. Targeted fix, hard reset, or full rethink — the right response depends on the right diagnosis.
---

Not every problem is a bug. Not every bug needs debugging.

When something goes wrong with AI-assisted development, the instinct is to keep prompting — describe the problem, ask for a fix, get another broken version, describe that problem, ask for another fix. The session gets longer. The context gets polluted. The code gets worse.

The problem is not the code. The problem is not knowing what type of failure you are dealing with.

This skill diagnoses the failure first. Then it prescribes the right response. Those are two separate steps and they cannot be swapped.

---

## Step 1 — Gather the Facts Before Asking

Before asking the developer anything, do your own homework:

- Check `git status` and `git diff` — what has actually changed since the last known good state?
- Run existing tests if they exist — failed tests immediately narrow the search space
- Check for obvious environment issues — is the dev server running? Are there missing env vars? Is a port occupied? Is a dependency missing?

These three checks take seconds and often make the developer's description unnecessary.

## Step 2 — Describe What Went Wrong

Now ask the developer to describe the problem. The skill listens before doing anything else.

Ask:

```
Describe what is wrong. Be specific:
- What did you expect to happen?
- What happened instead?
- How many times have you tried to fix it already?
```

Read the answer carefully. The number of fix attempts is important — it tells you whether this is a fresh problem or a session that has already gone wrong.

Combine their description with what you found in Step 1 to form a complete picture.

---

## Step 3 — Rule Out Environment Issues First

Before classifying the failure mode, check if this is a code problem or an environment problem. Environment issues disguise themselves as bugs:

- A service not running (database, API, cache)
- A missing or incorrect environment variable
- A port already in use
- A stale cache or build artifact
- A migration not run
- A dependency not installed after a branch switch
- Wrong Node/Python/runtime version

If the problem is environmental, say so:

```
This is not a code issue — it is an environment issue.

[What is wrong with the environment and how to fix it]
```

Fix the environment. Do not classify it as a failure mode.

If the environment is fine, proceed to failure mode identification.

---

## Step 4 — Identify the Failure Mode

Based on the combined evidence (your investigation + developer description), determine which of three failure modes this is.

### Failure Mode 1 — A specific thing is broken

**Signs:**

- The problem is isolated — one component, one function, one route
- The rest of the project works correctly
- This is the first or second attempt at fixing it
- The error message or wrong behaviour is clear and specific
- Git diff shows the change that likely caused it

**What it means:**
This is a normal bug. It has a root cause that can be found and fixed precisely.

**Response:** Targeted fix — go to Step 5A.

---

### Failure Mode 2 — The session has gone wrong

**Signs:**

- Multiple fix attempts have made things worse or created new problems
- The code has become tangled — fixes are patching fixes
- Git diff shows a large volume of scattered changes
- Context in this session is full of failed attempts
- It is no longer clear what the original problem was

**What it means:**
The session is polluted. More prompting will not help — it will compound the damage. The feature needs to be rebuilt in a clean context, not patched further.

**Response:** Hard reset — go to Step 5B.

---

### Failure Mode 3 — The foundation is wrong

**Signs:**

- The code runs but produces fundamentally wrong behaviour
- The agent has been confidently building something that misunderstands a core requirement, library API, or architectural pattern
- The problem is not a bug in the implementation — the implementation itself is wrong
- Fixing individual pieces will not help because the approach is incorrect

**What it means:**
This is not a debugging problem. The approach needs to be reconsidered before any code is written. More implementation in the wrong direction makes things harder to untangle.

**Response:** Rethink — go to Step 5C.

---

Tell the developer which failure mode this is before proceeding:

```
This looks like Failure Mode [1/2/3] — [name].

[One sentence explaining why you identified it this way.]

Here is how we handle this:
```

---

## Step 5A — Targeted Fix

For Failure Mode 1.

### Diagnose before touching code

Use the information you already gathered in Step 1. If needed, ask the developer to share:

- The exact error message or wrong behaviour
- The specific file or function where it happens
- What the code is supposed to do versus what it actually does

Read the relevant code. Do not read the entire codebase — only what is directly relevant to the problem. Use `git diff` to see exactly what changed.

### Find the root cause

Identify the root cause before suggesting any fix. A root cause is the actual reason the problem exists — not a symptom of it.

State the root cause clearly:

```
Root cause: [specific explanation of why this is happening]

This is different from the symptom because: [explanation]
```

### Suggest a precise fix

Describe the fix that addresses the root cause. Not a workaround. Not a patch on top of broken code.

```
Fix: [what needs to change and why]

This will resolve the root cause because: [explanation]
```

Wait for the developer to confirm before making any changes.

### If the fix does not work

If the suggested fix does not resolve the problem — stop. Do not suggest another fix immediately.

Re-examine the root cause diagnosis. If the fix did not work, the root cause was probably wrong. Diagnose again from the beginning before trying again.

If two root cause diagnoses have both been wrong — this may actually be Failure Mode 2 or 3. Re-evaluate.

---

## Step 5B — Hard Reset

For Failure Mode 2.

### Use git before going nuclear

Before ending the session entirely, check if git can cleanly restore the codebase:

- Can `git stash` save the current mess for reference while restoring a clean state?
- Is there a recent good commit to revert to with `git checkout` or `git revert`?
- Can specific files be restored with `git checkout -- [file]` while keeping good changes?

A fresh session with clean code is better than a fresh session with polluted code still in the working directory.

```
Before we reset the session, let me check git for recovery options:

[What git can do to restore a clean state]

Should I [restore to last good commit / stash current changes / etc.]
before we end this session?
```

### Acknowledge the situation honestly

```
This session has gone too far in the wrong direction
to recover by patching. The right move is a clean start.

This is not a failure — it is the correct response
to a polluted context. A fresh session with clear intent
will be faster than continuing here.
```

### Save what is worth keeping

Before the session ends, extract anything valuable from the current state:

- What was the original feature supposed to do?
- What parts of the current implementation, if any, are actually correct?
- What has been learned about what does not work?
- What should the next session avoid?

Write this as a brief reset note:

```
## Reset Note — [Feature Name]

### What we were building
[Original feature description]

### What went wrong
[Honest summary of how the session went off track]

### What to avoid next time
[Specific approaches or patterns that did not work]

### Starting point for next session
[Where to begin fresh — what to keep, what to discard]

### Git state
[What was done to restore the codebase — stash hash, reverted commit, etc.]
```

### Instruct the developer

```
Next steps:

1. Save this reset note somewhere accessible
2. End this session completely
3. Start a fresh session
4. Begin with /remember restore if memory exists
5. Approach [feature name] again with the reset note as context

Do not continue in this session.
```

---

## Step 5C — Rethink

For Failure Mode 3.

### Name the wrong assumption

The foundation being wrong means something was assumed that should not have been. Find it.

```
The core issue is not a bug — it is a wrong assumption:

Assumed: [what was assumed]
Reality: [what is actually true]

This means the current implementation cannot be fixed
by patching. The approach needs to change.
```

### Propose the correct approach

Based on the correct understanding, describe what the approach should have been:

```
Correct approach: [description]

Key difference from current approach: [explanation]

What needs to be discarded: [what cannot be salvaged]
What can be kept: [what is still valid]
```

### Do not start rebuilding immediately

A rethink needs the developer to understand and agree before any code changes. Present the analysis and wait for confirmation.

```
Does this diagnosis match your understanding?

If yes — we can start fresh with the correct approach.
If no — tell me what I am getting wrong.
```

Only after the developer confirms does any rebuilding begin.

---

## The Principle

The worst thing you can do when something is broken is keep doing the same thing faster.

Diagnose first. Respond correctly. Different failures need different responses — and knowing which failure you are dealing with is more than half the solution.
