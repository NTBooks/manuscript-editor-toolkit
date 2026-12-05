# Rules of the World

Set out the rules the plot depends on, and where the story leans on each one or strains it. Output to `world_rules.md`.

Every book has such rules, not only fantasy: what is possible, what the law and custom are, how far and fast people can travel, who can know what.

## Steps

### 1. Check prerequisites

- `scene_index.md` must exist. If not, tell the user to run `/scene-guide` first.
- If `story_bible.md` exists, read its World Rules section and start from it, correcting it against the scene index.
- Read `book_state.md` if it exists (see "Book State" in CLAUDE.md).

### 2. List the rules

From the scene index, list between 6 and 20 rules: the ones the plot depends on.

Kinds:

- **how the world works:** nature, science, magic, technology, what a body or a machine can do
- **law, custom and institutions:** courts, church, family duty, rank
- **money and class**
- **travel and distance:** how long journeys take, what separates places
- **what people can know:** how news travels, who can have seen what
- **how the story is told:** who narrates, what they could have witnessed, how the reader comes to hear it

For each rule: a short name; a statement of what is true in this book, in the book's own terms; the chapters where the reader learns it; and the chapters where the plot depends on it holding.

State rules as the book has them. Whether they match the real world is not the question.

### 3. Find where each rule is stated

For each rule, Grep `chapters/` for the terms that carry it and quote the line or lines where the book establishes it, exactly, with `ch.N, line L`. A rule you cannot find stated or shown is an inference: mark it "inferred" and say from what.

### 4. Find where each rule is strained

For each rule, look for places where events seem to bend or break it: a journey faster than the book's own distances allow, someone knowing what the rule says they cannot, an ability that works differently the second time. Search the scene index first, then grep, then read only the passages found.

A strain is the world not behaving as the book said it does. A character breaking a promise, or a threat being carried out, is plot, not a strained rule: leave those out.

For each strain: the chapter, one sentence on how, and the quoted lines. A rule broken on purpose, with the story noticing, still goes in: say that it is noticed.

### 5. Write `world_rules.md`

```markdown
# Rules of the World

## Overview
[N] rules the plot depends on. [n] are strained somewhere.

| Rule | Kind | Established | Relied on | Strained |
|---|---|---|---|---|

## The Rules
### [Rule]
**Kind:** ...
**What is true:** ...
**Established:** ch.N, line L: "exact quote"
**Relied on:** ch.A, ch.B
**Strained:**
  - ch.N, line L: [how] "exact quote"

## Where a Rule Is Strained
- **ch.N**, [rule]: [how]

## Notes
- A strain is a place to check, not a mistake.
```

### Handling $ARGUMENTS

- A kind (`travel`, `law`, `magic`): only rules of that kind.
- `strains only`: skip rules that always hold.

$ARGUMENTS
