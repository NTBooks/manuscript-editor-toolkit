# Plot Threads and Holes

List everything the book sets up, find where each is paid off or left hanging, and flag places where the story's logic may not hold. Output to `plot_threads.md`.

## Steps

### 1. Check prerequisites

- `scene_index.md` must exist. If not, tell the user to run `/scene-guide` first.
- Read `book_state.md` if it exists (see "Book State" in CLAUDE.md). Its "Where things stand" section lists open threads as of the last chapter, and its State changes log shows who knows what and when.

### 2. List what each chapter opens

Work through the scene index in batches of about 30 chapters. For each chapter, list every thread it opens: something a reader will expect the book to come back to.

Kinds:

- **promise:** someone undertakes to do something
- **threat:** someone or something is set to cause harm
- **question:** the reader is made to wonder who, why or what
- **planted object:** a thing is introduced with enough weight that it should matter later
- **secret:** someone knows or hides something
- **goal:** someone sets out to get or do something
- **warning:** someone is told what will happen if they go on

List a thread once, in the chapter where it is first opened. At most four for a chapter, and only ones a reader would notice if they were never mentioned again. Skip anything opened and closed inside the same chapter.

### 3. Find each payoff

For every thread, search forward for where the book comes back to it: first in the scene index, then with Grep in `chapters/` for the names and objects involved. A thread closed in one line will not be in the scene index, so grep before calling anything dropped.

Give each a status:

- **paid off:** the promise is kept or broken, the threat lands or is removed, the question is answered, the object is used
- **partly paid off:** it comes back, but something the setup raised is still unanswered
- **left open:** the book ends with it unresolved, which can be deliberate
- **dropped:** it is never mentioned again after the chapter that opens it

Record the chapter or chapters of the payoff and one sentence on how it is paid off or what is still unanswered. For a dropped or open thread, record what you grepped for.

### 4. Look for holes

From the scene index and the book state, list places where the logic may not hold. Flag few, and only ones that would matter:

- something happens with no cause shown, or a problem is solved by luck alone
- someone knows a thing they have had no way to learn, or fails to use what they know
- an ability, a tool or a rule that would have solved an earlier problem
- someone acts against what they want with no reason given
- a consequence that should follow from an event and never does

Before reporting a hole, read the chapter or chapters concerned (targeted reads only) and confirm it. Quote the lines that show it, exactly, with `ch.N, line L`. If the text answers the objection, drop it. For each that survives, say whether the book may mean it (an unreliable or secretive narrator, for instance).

### 5. Write `plot_threads.md`

```markdown
# Plot Threads and Open Questions

## Overview
[N] threads opened. [n] paid off, [n] partly paid off, [n] left open, [n] dropped.

## Thread Tracker
| # | Kind | Thread | Who | Opened | Paid off | Chapters carried | Status |
|---:|---|---|---|---|---|---:|---|

## Not Fully Paid Off
- **Dropped** (opened ch.N): [thread]. Searched for: [terms]. [note]
- **Left open** (opened ch.N, last touched ch.M): [thread]. [what is unanswered]

## Longest Waits
- [N] chapters (ch.A to ch.B): [thread]

## Possible Plot Holes
### [Title]
**Chapters:** ch.N, ch.M
**What may not follow:** ...
**Evidence:**
  - ch.N, line L: "exact quote"
**Could be intended:** ...

## Notes
- "Left open" is often a choice. The list shows what a reader is still holding at the end.
```

No fixes in prose. If the user wants to act on a hole, point them to `/propose`.

### Handling $ARGUMENTS

- `threads only` or `holes only`: produce just that half.
- A character or object name: track only threads that concern it.

$ARGUMENTS
