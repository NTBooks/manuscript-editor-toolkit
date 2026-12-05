# Check Event Chronology

Audit the manuscript's timeline for consistency. Look for contradictions in dates, times, seasons, character ages, event ordering, and cause-effect sequences.

## Process

### 1. Build a timeline from the index

**Start with `scene_index.md`** (required). If it doesn't exist, tell the user to run `/scene-guide` first. The scene index gives you the event sequence without reading any chapter files.

**Read `book_state.md` first** (see "Book State" in CLAUDE.md). The Narration table matters most here: in a framed or nested story the order events are told in is not the order they happened in, and a marker like "three years ago" counts back from the narrator's present, not the chapter's. The State changes log gives fixed points (a death, a marriage, a journey) that every other marker has to fit around. If `book_state.md` does not exist, run `/scene-guide` again to build it; an index made before it existed will not have one.

### 2. Grep for temporal markers

Before reading any chapters, grep across `chapters/` for temporal keywords to build a raw timeline:

- Dates and years: grep for digit patterns like `19\d\d`, `20\d\d`, month names, day names
- Duration words: "later," "ago," "week," "month," "year," "hour," "morning," "evening," "night"
- Sequence markers: "next day," "that night," "before," "after," "meanwhile"
- Ages: grep for character names near "old," "age," "birthday," "born," "grade," "graduated"
- Seasons: "snow," "winter," "summer," "spring," "fall," "autumn," "cold," "heat"

Compile the grep results with chapter and line numbers, taking the chapter from the file each match is in (`chapters/chapter11.md` is ch.11) and keeping the matched text exactly. This gives you temporal data without reading full chapters.

For a long book, work through the grep results a few chapters at a time and write the markers to a scratch list as you go, rather than holding the whole book's matches in view at once.

### 3. Targeted reads for ambiguities

Only read specific chapter passages when:
- Two grep results appear to contradict each other
- A timeline sequence can't be resolved from the scene index + grep data alone
- You need surrounding context to determine if a reference is literal or figurative

Read only the relevant lines (use offset/limit), not the full chapter.

### 4. Check for contradictions

Look specifically for:
- Events ordered differently in different chapters
- Travel times that don't match real-world distances
- Characters in two places at the same time
- Age math that doesn't add up
- Seasonal contradictions (snow in a month/location that wouldn't have it)
- Day-of-week inconsistencies
- Historical anachronisms (technology, events, or slang that didn't exist in the stated year)
- Pregnancy, school year, or legal timelines that don't track

### 5. Generate the report

Save to `chronology_check.md`:

```markdown
# Chronology Audit

## Chapter Numbering
[Copy from scene_index.md if headings and file numbers differ]

## Established Timeline
[Ordered list of key events with chapter references and dates/times]

## Issues Found

### [Issue Title]
**Chapters:** [ch.N, ch.M]
**Contradiction:** [what doesn't match]
**Evidence:**
- ch.N, line X: "[exact quote]"
- ch.M, line Y: "[exact quote]"

**Suggested fix:** [describe the fix editorially — do not write prose]

### [Next issue...]

## Ambiguities
[Timeline points that aren't contradictions but could confuse attentive readers]

## Clean
[Areas checked with no issues found]
```

### 6. Be conservative

- Only flag clear contradictions, not style choices
- An issue needs two quotes that cannot both be true. Before saving, grep each quote in the chapter file it is cited from; fix or drop anything you cannot find
- Work only from the manuscript. Do not check the story's dates against what you remember of the book or of another edition (real-world history and geography are fair game)
- If the timeline is intentionally non-linear, note the structure but don't flag it as an error
- Distinguish between errors the author should fix and ambiguities that are fine to leave

$ARGUMENTS
