# Generate Scene Guide

Generate a compact scene-by-scene index of the manuscript for quick navigation and editorial reference.

## Process

This command processes the manuscript economically to minimize context usage.

### 1. Check for chapter files

If `chapters/` exists with chapter files, use those (preferred). Otherwise, tell the user to run `/split` first, or parse `novel.txt` directly if they prefer.

### 2. Process chapters in batches

Read up to 5 chapters at a time, fewer when they are long (keep a batch under about 10,000 words; `wc -w chapters/*` tells you). For each chapter, extract:

- **Heading:** The chapter's own heading, copied from the first line of the file (for example "Letter 2" or "Chapter 7 — The Storm")
- **POV:** Whose point of view the chapter is told from, and the mode (first person, close third, omniscient). If it changes at a scene break, say where.
- **Location:** Where the scene takes place
- **Characters:** Who appears (speaking or acting, not just mentioned)
- **Summary:** 2-3 sentences covering what happens. Factual, not interpretive.
- **Key events:** Major plot points, reveals, decisions, or turning points (1-3 bullet points)
- **Key reveals:** (only when there is one) what the reader or a character learns here that changes the picture
- **Blind spot:** (only when there is one) what the POV character does not know or misreads in this chapter

**Chapter numbers.** The entry number is the file number: `chapters/chapter11.md` is `### Chapter 11`, whatever its heading says. Never renumber to match the book's headings; the Heading field carries those.

**Names.** Each batch is read without the earlier chapters in view, so names drift unless you stop it:

- Before each batch, re-read the Characters lines already written and reuse those exact names.
- One person gets one name throughout: the fullest name the book uses ("Elizabeth Lavenza", not "Elizabeth" in one chapter and "Miss Lavenza" in another). A character with no name gets one fixed label ("the creature", "the old man (De Lacey's father)").
- When a later chapter reveals that two names are the same person, go back and change the earlier entries.
- Separate names with commas and never put a comma inside one entry: write "two beggars (unnamed)", not "beggars (unnamed, two)".

**Source only.** Record what these chapter files say. Do not fill gaps from memory of the book or of any other edition.

### 3. Write scene_index.md incrementally

After each batch of 5 chapters, append the entries to `scene_index.md`. Use this format:

```markdown
# Scene Index

## How to Use
Each entry has: Heading, POV, Location, Characters, Summary, and Key events.
Chapter numbers are file numbers (chapter11.md is Chapter 11); the Heading line gives the book's own label.
Use this to navigate the manuscript without re-reading full chapters.

---

## [Part/Section Header, if applicable]

### Chapter 1
**Heading:** [the chapter's own heading]  
**POV:** [character, mode]  
**Location:** [place]  
**Characters:** [names]  
**Summary:** [2-3 sentences]  
**Key events:**
- [event 1]
- [event 2]

**Key reveals:** [optional]  
**Blind spot:** [optional]

---

### Chapter 2
...
```

### 4. Add character reference

After processing all chapters, add a **Quick Character Reference** section at the top of the file (below the "How to Use" section). List every character who appears in more than one chapter with a one-line description. Put every other name the book uses for that person in the "also" list; other commands use it to merge them:

```markdown
## Quick Character Reference
- **[Canonical name]** (also: [other name]; [nickname]): [role/relationship, 10 words max]
- **[Canonical name]:** [role/relationship, 10 words max]
```

Then check the names once across the whole file: grep the Characters lines, and wherever two spellings or forms of one person remain, change them to the canonical name.

### 5. Add the chapter numbering table

If any chapter's heading number differs from its file number (letters, a prologue, parts that restart numbering), add this below the character reference. Other reports copy it:

```markdown
## Chapter Numbering
| Cited as | Heading in the book |
|---|---|
| ch.1 | Letter 1 |
| ch.5 | Chapter 1 |
```

If file numbers and headings agree throughout, write one line saying so instead.

### 6. Report

Tell the user:
- How many chapters were indexed
- The character count
- That the scene index is ready for use with `/find` and `/propose`

## Economy Guidelines

- Do NOT read the entire manuscript at once
- Summaries should be factual. Save interpretation for editorial work.
- If a chapter is very short (under 500 words), still give it a full entry but note its brevity
- Focus on scenes with action, dialog, or character development
- The finished index should be usable as a standalone navigation tool by someone who has read the book

$ARGUMENTS
