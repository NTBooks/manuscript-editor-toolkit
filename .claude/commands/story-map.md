# Story Map

List every place the story visits, the route through them stop by stop, and each main character's journey. Output to `story_map.md`.

Worked from the Location and Characters lines of `scene_index.md`. Nothing is added from outside the book.

## Steps

### 1. Check prerequisites

`scene_index.md` must exist. If not, tell the user to run `/scene-guide` first. Read `book_state.md` if it exists.

### 2. Pull the locations with a script

Write and run a short script that prints, for each `### Chapter N` entry in `scene_index.md`, its Location line and its Characters line, one chapter per line. Do not read the scene index into the conversation for this.

### 3. Name the places

From that list, make one entry for every real place the story visits:

- Merge different wordings of the same place ("the cottage", "the De Lacey cottage").
- Give each a short **name**, the **region** it lies in (a country, a city, a stretch of sea: the widest area the book names for it, with the same wording for every place in that area), and a **kind** (city, village, house, room, ship, road, wilderness).
- A place only talked about, never visited, is left out.
- If the book does not say what region a place is in, write "Not stated". Do not supply geography from your own knowledge.

### 4. Build the route

For every chapter, in order, list the places its scenes happen in, in the order they happen: one to four stops for a chapter. Number the stops through the whole book. Mark return visits ("visit 2").

### 5. Build the journeys

For each main character (at most six, by chapter count), list the places they are in, in order, as legs with the chapters spent there. Merge neighbouring chapters in the same place into one leg. A character cannot be in a place in a chapter where they are not listed as present.

Where a leg's start and end are both dated in the book (see `chronology_check.md` if it exists), note the time the journey took.

### 6. Write `story_map.md`

```markdown
# Story Map

## Overview
[N] places in [n] regions, [n] stops in all.

## Route
| Stop | Chapter | Place | Region | Who is there |
|---:|---|---|---|---|

## Places
| Place | Region | Kind | Chapters | Stops |
|---|---|---|---|---:|

## Journeys
### [Name]
1. [Place] (ch.A to ch.B)
2. [Place] (ch.C)

## Notes
- Regions are the widest area the book names for a place. `/chronology` tests whether the journeys fit the time the book allows.
```

### Handling $ARGUMENTS

- A character name: that character's journey only.
- A place name: every visit to that place, with who is there.

$ARGUMENTS
