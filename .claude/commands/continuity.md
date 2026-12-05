# Check Continuity

Audit the manuscript for continuity errors across chapters: character details, objects, settings, and facts that should remain consistent.

## What to Track

### Characters
- Physical descriptions (hair, height, scars, distinguishing features)
- Names and nicknames (consistent spelling, who uses which name)
- Relationships (family, friends, romantic, professional)
- Backstory facts (hometown, education, career, key life events)

### Objects and Props
- Items introduced should persist or be explicitly removed
- Vehicle details (make, model, color)
- Money amounts that should add up
- Clothing in continuous scenes

### Settings
- Room layouts and geography
- Distances between locations
- Building descriptions
- Weather consistency within the same timeframe

### Facts and Logic
- Rules of the story world applied consistently
- Information characters know vs. don't know (no acting on unlearned info)
- Cause-and-effect chains

## Process: Grep-First, Read-Second

### 1. Start with scene_index.md

Required. If it doesn't exist, tell the user to run `/scene-guide` first. Use it to identify which chapters share characters, locations, and objects.

### 1a. Load the book state

**Read `book_state.md` first** (see "Book State" in CLAUDE.md). Its Cast table gives every name a person goes by, so a detail under a nickname and one under the full name are compared as one person's record. Its State changes log is itself a list of things to check: nobody acts after their death, nobody holds an object after it was destroyed or given away, nobody knows a secret before the chapter where they learn it. Its Narration table says who "I" is in each chapter, so a first-person detail is filed under the right name before it is compared. If `book_state.md` does not exist, run `/scene-guide` again to build it; an index made before it existed will not have one.

When a grep match needs context, read the scene index Summary of the chapter before it and the chapter after it before deciding it is a conflict: many apparent contradictions are a change the book made on purpose in between.

### 2. Grep by category

Run targeted greps across `chapters/` before reading any files:

- **Character descriptions:** grep for character names near physical descriptors ("hair," "eyes," "tall," "short," "scar," etc.)
- **Names/nicknames:** grep for each character name and its variants (the "also" list in the Quick Character Reference) to find inconsistent spelling. Treat every name on one person's list as the same person: a detail given under a nickname in one chapter and the full name in another is one character's record
- **Vehicles:** grep for car makes, models, colors
- **Money:** grep for dollar amounts, "paid," "cost," "owed," "borrowed"
- **Locations:** grep for place names and addresses
- **Ages:** grep for character names near "old," "age," numbers

Take the chapter number from the file each match is in (`chapters/chapter11.md` is ch.11) and keep the matched text exactly. For a long book, go a category at a time and write what you find to the Character Tracker as you go.

If `story_bible.md` exists, use it as a list of what to check, not as the truth: it was built from the same manuscript and can carry the same slips.

### 3. Targeted reads only for conflicts

When grep results show the same detail described differently in two chapters, read only those specific lines (with offset/limit) to verify the conflict in context.

### 4. Save the report

Write to `continuity_check.md`:

```markdown
# Continuity Audit

## Chapter Numbering
[Copy from scene_index.md if headings and file numbers differ]

## Character Tracker
### [Character Name]
- [Detail]: [value] (ch.N, line X)
- [Detail]: [value] (ch.M, line Y) -- CONFLICT: [describe]

## Issues Found

### [Issue Title]
**Type:** character / object / setting / logic
**Chapters:** [ch.N, ch.M]
**Conflict:** [what doesn't match]
**Evidence:**
- ch.N, line X: "[exact quote]"
- ch.M, line Y: "[exact quote]"

**Severity:** minor / major
**Suggested fix:** [which version to keep and why — do not write replacement prose]

## Clean
[Categories checked with no issues found]
```

## Guidelines

- Grep results are your primary evidence. Only read chapter text to disambiguate.
- An issue needs two quotes that cannot both be true. Before saving, grep each quote in the chapter file it is cited from; fix or drop anything you cannot find
- Work only from the manuscript. A detail that differs from another edition or an adaptation you remember is not a conflict
- A detail that changes because the story changes it (a haircut, a move, a character growing up) is not a conflict
- Minor inconsistencies deserve a note, not an alarm
- If an inconsistency might be intentional (unreliable narrator, character lying), note it but don't assume it's an error
- Suggested fixes describe the editorial change, not the new prose

$ARGUMENTS
