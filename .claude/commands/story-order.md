# Story Order

List the chapters in the order their events happen, as against the order the book tells them. For books with flashbacks, frames, or the same days seen more than once. Output to `story_order.md`.

This is a reading order. It lists chapters; it never rearranges or rewrites the manuscript.

## Steps

### 1. Check prerequisites

- `scene_index.md` must exist. If not, tell the user to run `/scene-guide` first.
- Read `book_state.md` if it exists: its Narration table says who tells each chapter and inside which frame, which is most of what this command needs.
- If `chronology_check.md` exists, read its Established Timeline: it has the dated events with quoted evidence.

### 2. Place every chapter

Put every chapter in the order its main events happen in the story's own time.

- A chapter that is one character telling another about the past is placed when the events told happened, not when the telling happens. A chapter that mixes both is placed by where most of it is spent.
- Chapters that cover the same stretch of time from different viewpoints sit next to each other, in book order.
- Where nothing fixes a chapter's time, keep the book's order.

For each chapter record **when** its main events happen, as exactly as the book allows. Where the placement depends on a date or a phrase, Grep for it and cite `ch.N, line L`.

Every chapter appears exactly once. Count them against `ls chapters/ | wc -l` before writing.

### 3. Write `story_order.md`

```markdown
# Story Order

## How the Book Is Told
[Two or three sentences: straight through, framed by a later narrator, in flashbacks, the same events more than once.]

[N] of [M] chapters sit somewhere other than where their events fall.

## Chapters in Story Order
| Story order | Chapter | When | Place in the book | Moved |
|---:|---|---|---:|---|
| 1 | ch.5 | 1770s, Geneva | 5 | 4 earlier |

## What Moves and Why
- **ch.N** ([n] earlier / later): [one sentence]

## Notes
- A chapter that covers years is placed by where most of it is spent.
```

### Handling $ARGUMENTS

- `file`: also write `novel_in_order.md` by concatenating the chapter files in story order with a script (no manuscript text passes through the conversation). The original files are not changed.

$ARGUMENTS
