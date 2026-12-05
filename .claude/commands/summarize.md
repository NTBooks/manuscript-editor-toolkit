# Summarize Manuscript

Generate a chapter-by-chapter plot summary of the entire manuscript. This is the foundation document for query letters, synopses, and pitch materials.

## Process

### 1. Check for existing resources

- If `scene_index.md` exists, use it as a starting framework (saves significant work)
- If `chapters/` exists, use chapter files. Otherwise, tell the user to run `/split` first.

**Read `book_state.md` first** (see "Book State" in CLAUDE.md). Use the State changes log to keep each chapter's summary consistent with what came before it, and the Narration table to say whose account a chapter is. If `book_state.md` does not exist, run `/scene-guide` again to build it; an index made before it existed will not have one.

When you do read a chapter file, read the scene index Summary of the chapter before it (the recap) and the one after it (the look ahead) first. A summary should say what the chapter changes and what it sets up, and you cannot see either from the chapter alone.

Name objects and people exactly as the chapter does (whose portrait, whose letter). If the scene index and the chapter file disagree, the chapter file is right.

### 2. Build the summary

**If scene_index.md exists:**
Read scene_index.md first. For each chapter, you already have location, characters, summary, and key events. Expand each entry into 2-4 sentences of narrative summary that capture: what happens, why it matters, and what it changes. Read the actual chapter file only when the scene index entry is too thin to write a useful summary (ambiguous key events, missing the emotional stakes or resolution of the scene).

**If scene_index.md does not exist:**
Process chapters in batches of 5. For each chapter, read it and write a 2-4 sentence narrative summary covering: what happens, why it matters, and what it changes.

### 3. Write book_summary.md

Save to `book_summary.md` in the project root:

```markdown
# [Book Title] — Plot Summary

## Overview
[3-5 sentences: protagonist(s), central conflict, setting, stakes, and how it ends. 
This is the entire book in one paragraph. SPOIL THE ENDING.]

## Chapter Summaries

### ch.1 — [the chapter's own heading]
[2-4 sentences. What happens, why it matters, what changes.]

### ch.2 — [the chapter's own heading]
[2-4 sentences.]

...

### ch.[N] — [heading] (Final)
[2-4 sentences. How the story resolves. Do not hedge or tease — state the ending plainly.]

## Character Summary
- **[Name]:** [Role, arc in one sentence — where they start, where they end]

## Key Themes
- [Theme 1]: [one sentence on how it manifests]
- [Theme 2]: [one sentence]
```

### 4. Economy rules

- Lean on scene_index.md heavily if it exists — only read chapter files to fill gaps
- Summaries are factual and plot-focused, not literary analysis
- Number the summaries by chapter file (ch.N) and give each chapter's own heading beside it, taken from the Heading field in scene_index.md
- Summarise this manuscript only. If you know the book, do not add events, names or an ending from memory of it or of another edition
- Use the canonical character names from the Quick Character Reference
- Include every major plot turn, reveal, and resolution
- Do NOT omit the ending or any late-game twists — this document exists to spoil
- Keep each chapter summary to 2-4 sentences max; the full document should be readable in 5 minutes

$ARGUMENTS
