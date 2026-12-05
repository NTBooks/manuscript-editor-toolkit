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
- **Characters:** Everyone physically present in the chapter's scenes (rules below)
- **Summary:** 2-3 sentences covering what happens. Factual, not interpretive.
- **Key events:** Major plot points, reveals, decisions, or turning points (1-3 bullet points)
- **State changes:** (only when there are any) each lasting change in this chapter, one per line, with the full name of who or what it happens to: a death, birth, marriage or engagement, a serious injury or illness, an arrest or release, someone moving away or arriving to stay, an object made, destroyed, lost or changing hands, a secret a named person learns. Things that are true from here on, not passing events.
- **Key reveals:** (only when there is one) what the reader or a character learns here that changes the picture
- **Blind spot:** (only when there is one) what the POV character does not know or misreads in this chapter

**Chapter numbers.** The entry number is the file number: `chapters/chapter11.md` is `### Chapter 11`, whatever its heading says. Never renumber to match the book's headings; the Heading field carries those.

**Names.** Each batch is read without the earlier chapters in view, so names drift unless you stop it:

- Before each batch, re-read the Characters lines already written and reuse those exact names.
- One person gets one name throughout: the fullest name the book uses ("Elizabeth Lavenza", not "Elizabeth" in one chapter and "Miss Lavenza" in another). A character with no name gets one fixed label ("the creature", "the old man (De Lacey's father)").
- When a later chapter reveals that two names are the same person, go back and change the earlier entries.
- Separate names with commas and never put a comma inside one entry: write "two beggars (unnamed)", not "beggars (unnamed, two)".

**Who counts as present.** The Characters line feeds the appearance matrix, the bible and every search, so get it right both ways:

- List everyone who is physically in a scene of the chapter and speaks, acts or is acted upon, including the POV character and anyone they are with for a stretch of it (travelling, living or talking with them), even if that person says little.
- Include someone present but unnamed or not yet identified, under the fixed label you use for them ("the stranger", "the creature"). A being that is seen, chased, attacked or brought into existence in the chapter is present.
- Leave out anyone who is only mentioned, remembered, written about, written to or mourned: the writer of a letter that is read out, the absent person a letter is addressed to, the dead, and people in a story one character tells another (unless that told story is what the chapter consists of).
- Check each entry both ways before moving on: everyone the Summary and Key events show as present is in Characters, and nobody in Characters is absent from the chapter's scenes.

**Say exactly what the text says.** In Summary and Key events, name objects and people as the chapter does (whose portrait, whose letter, who did what to whom) and keep events in the order they happen.

**Names the book prints, nothing more.** Give a person the fullest name the manuscript itself prints, and no more. If the book only ever calls someone "Marcus" or "Ms Galvez", that is the name; never supply a surname or a first name the text does not print, however natural it sounds. The same goes for places and organisations: the book's word or a plain description, never a coined name.

**Front matter is not a chapter of story.** If the first chapter file opens with a title page, licence line or dedication, index the chapter that follows it; note the front matter in the Heading field and do not summarise it as a scene.

**Source only.** Record what these chapter files say. Do not fill gaps from memory of the book or of any other edition.

### 2a. Keep the book state between batches

Each batch is read without the earlier chapters in view. `book_state.md` is what carries the book across that gap (see "Book State" in CLAUDE.md).

**Before each batch:** read `book_state.md` as it stands, and the Summary lines of the last two chapters indexed (the recap). Skim the first lines of the next chapter file after the batch, so you know what these chapters lead into (the look ahead). Use all of it to decide who "I" is, which name a person goes by, who can be present, and what a remark refers to.

**After each batch:** update `book_state.md` before starting the next one:

```markdown
# Book State
_Working record carried between slices. Built by /scene-guide; read by every command that reads chapters. Not a source: cite the manuscript, not this file._

## Narration
| Chapter | Told by | "I" is | Frame |
|---|---|---|---|
| ch.1 | Robert Walton, letter to his sister | Robert Walton | outer frame |
| ch.5 | Victor Frankenstein, as told to Walton | Victor Frankenstein | inside Walton's letters |

## Cast (as of ch.N)
| Name | Also called | Who they are | First seen | Status |
|---|---|---|---|---|
| Alphonse Frankenstein | Victor's father; M. Frankenstein | Victor's father, a Geneva magistrate | ch.5 | alive, in Geneva |
| Caroline Beaufort | Victor's mother; Madame Frankenstein | Victor's mother | ch.5 | dead (ch.7, scarlet fever) |

## State changes
- ch.7: Caroline Beaufort dies of scarlet fever caught while nursing Elizabeth Lavenza.
- ch.9: The creature is brought to life at Ingolstadt and disappears from Victor Frankenstein's rooms.

## Where things stand after ch.N
- **Time:** [season, year or elapsed time, as far as stated]
- **Place:** [where the main characters are]
- **Open threads:** [promises, threats, secrets held, questions not yet answered]
```

Add a Narration row for every chapter in the batch. Add or update Cast rows (a new name for a known person goes in "Also called", not in a new row). Append this batch's State changes lines. Rewrite "Where things stand". When a later chapter shows an earlier row was wrong, correct the row.

**Never skip a chapter.** If a chapter is too long to index with the rest of its batch, index it alone. If it is too long to read at once, read it in halves and write one entry. An entry is never left as a placeholder.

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

**State changes:** [optional]
- [who or what, what changed]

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

The description says who the person is and nothing else. Notes about your own merging ("same as X", "not a separate character") do not belong in it.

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

### 6. Check that nothing was skipped

An entry with an empty Summary counts as missing. If a batch came back with fewer entries than chapters, or with any entry empty, do not trust the rest of that batch: entries may have slid one place, each carrying the chapter after it. Discard the batch and index its chapters again one at a time, checking each entry against the first lines of its chapter file.

Count the chapter files (`ls chapters/ | wc -l`) and the entries in `scene_index.md` (`grep -c '^### Chapter' scene_index.md`). They must match. Index any chapter that is missing before reporting. Then make sure `book_state.md` has a Narration row for every chapter and that its "as of" chapter is the last one.

### 6a. Book scan

Run the book scan (see "Book Scan" in CLAUDE.md) on `scene_index.md` and `book_state.md` before reporting. Every other report is built on these two files, so a name invented here spreads to all of them.

### 7. Report

Tell the user:
- How many chapters were indexed, out of how many chapter files (the two numbers must be the same)
- The character count
- That the scene index is ready for use with `/find` and `/propose`

## Economy Guidelines

- Do NOT read the entire manuscript at once
- Summaries should be factual. Save interpretation for editorial work.
- If a chapter is very short (under 500 words), still give it a full entry but note its brevity
- Focus on scenes with action, dialog, or character development
- The finished index should be usable as a standalone navigation tool by someone who has read the book

$ARGUMENTS
