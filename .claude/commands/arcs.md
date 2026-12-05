# Character Arcs

Trace where each main character stands, chapter by chapter, and describe the arc that makes. Output to `character_arcs.md`.

Worked from `scene_index.md` and `book_state.md`. No chapter files are read unless an entry is too thin to place a character.

## Steps

### 1. Check prerequisites

- `scene_index.md` must exist. If not, tell the user to run `/scene-guide` first.
- Read `book_state.md` if it exists (see "Book State" in CLAUDE.md): its Cast table gives every name a person goes by, and its State changes log gives the deaths, departures and reversals that end or turn an arc.

### 2. Choose who to follow

Count how many chapters each character is listed in (the Characters line of each entry). Follow the eight listed most often, leaving out anyone in fewer than three chapters. If the user names characters in the arguments, follow those instead.

### 3. Place each character in each chapter

Work through the scene index in batches of about 25 chapters. For each chapter, give an entry for every followed character who is present in it, or to whom something lasting happens in it even while absent (they are accused, bereaved, betrayed). Give no entry for a character the chapter does not touch.

For each entry:

- **Fortune**, a whole number from -5 to 5: how things stand for this person at the end of the chapter, measured against what they themselves want. 5: what they want is in their hands. 0: neither winning nor losing. -5: the worst has happened to them. Judge by their own aims, not by whether they are good.
- **Where they stand**, in at most 15 words.
- **What changed** for them in this chapter, in at most 15 words, or nothing.

A character who dies gets one last entry, in the chapter of the death, and none after it. Check the State changes log: nobody has an entry after their death.

### 4. Describe each arc

For each character, from the entries above:

- **Wants:** what they are after, one sentence.
- **Starts / Ends:** where the book first shows them and where it leaves them. If they die or leave, the end says so.
- **Turns at:** the two to five chapters where their fortunes change direction most.
- **Shape:** two to six words ("steady fall", "rise then ruin", "flat until the last chapter").
- **Summary:** two sentences on how they get from start to end.

### 5. Write `character_arcs.md`

```markdown
# Character Arcs

## Overview
- **[Name]:** [shape]. [summary]

## Arc Chart
| Chapter | [Name 1] | [Name 2] | ... |
|---|---:|---:|---|
| ch.1 | 2 | | ... |

[A blank cell means the chapter does not touch them.]

Then one line per character as a sparkline of their fortunes, so the shapes can be compared at a glance:
[Name 1]: ▅▆▆▃▂▁▁▃▅
[Name 2]: ▃▃▄▅▆▇█▂▁

## [Name]
**Wants:** ...
**Starts:** ...
**Ends:** ...
**Turns at:** ch.N, ch.M

| Chapter | Fortune | Where they stand | What changed |
|---|---:|---|---|

## Notes
- Fortune is measured against what the character wants, not against what is good.
- A flat line is not a fault: some characters are there to stay the same while others change around them.
```

Cite chapters as `ch.N` (see "Chapter References" in CLAUDE.md). Write about the book, not about the scene index.

### Handling $ARGUMENTS

- Character names: follow only those characters.
- `chart only`: skip the per-character tables.

$ARGUMENTS
