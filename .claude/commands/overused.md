# Overused Words

Hunt the words writers lean on ("really," "just," "but," "though," "so," "very" and the like), then judge every use in its sentence: is the word load-bearing, or does the sentence say the same without it? Output to `overused_words.md`.

Counting is done by a script. Judging is done by you, in small batches, from an extract file. You never read the chapters for this command.

## Steps

### 1. Check prerequisites

`chapters/` must exist. If not, tell the user to run `/split` first.

Read `style_guide.md` if it exists. Words in its banned list are added to the watch list in step 2.

### 2. Write and run the extraction script

Write `overused_extract.mjs` to the project root:

```javascript
import { readFileSync, readdirSync, writeFileSync } from 'fs';
import { join } from 'path';

// Word or phrase -> a rough typical rate per 10,000 words of fiction. Ballpark figures, used only to rank.
const WATCH = {
  really: 4, very: 8, just: 15, quite: 3, rather: 3, actually: 2, suddenly: 2, somehow: 1, simply: 1.5, almost: 5, nearly: 2,
  even: 10, still: 9, only: 12, so: 25, then: 20, now: 15, but: 45, though: 5, although: 2, however: 2, yet: 4, well: 8,
  perhaps: 3, maybe: 4, probably: 2, certainly: 1.5, definitely: 0.5, totally: 0.3, completely: 1.5, literally: 0.2, basically: 0.2,
  anyway: 1, indeed: 1.5, seemed: 6, 'a little': 4, 'a bit': 1.5, 'of course': 2, 'sort of': 1, 'kind of': 1.5, 'at least': 2,
  'in fact': 1, 'began to': 2, 'started to': 1.5, 'for a moment': 1.5, 'after all': 1,
};
// Extra words from the command line (for example the style guide's banned words): node overused_extract.mjs "delve" "tapestry"
for (const w of process.argv.slice(2)) if (!(w.toLowerCase() in WATCH)) WATCH[w.toLowerCase()] = 1;

const PER_WORD = 150;  // most uses of one word to judge; commoner words are sampled evenly across the book
const TOTAL = 2000;    // most uses to judge in all
const MIN_COUNT = 5;   // ignore words used fewer times than this

const dir = join(process.cwd(), 'chapters');
const files = readdirSync(dir)
  .filter(f => /^chapter\d+\.(txt|md)$/.test(f))
  .sort((a, b) => parseInt(a.match(/\d+/)[0]) - parseInt(b.match(/\d+/)[0]));
if (!files.length) { console.error('No chapter files found. Run /split first.'); process.exit(1); }

const esc = s => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
const re = new RegExp(
  "(?<![A-Za-zÀ-ɏ'’-])(" +
  Object.keys(WATCH).sort((a, b) => b.length - a.length).map(w => esc(w).replace(/ /g, '\\s+')).join('|') +
  ")(?![A-Za-zÀ-ɏ]|['’-][A-Za-zÀ-ɏ])", 'gi');
const sentences = t => t.split(/(?<=[.!?…]["”’']?)\s+(?=["“‘']?[A-ZÀ-Þ])/).filter(s => s.trim());
const clip = (s, n) => (s.length > n ? '…' + s.slice(s.length - n).replace(/^\S*\s/, '') : s);

const found = new Map();
let bookWords = 0;
for (const file of files) {
  const ch = parseInt(file.match(/\d+/)[0]);
  readFileSync(join(dir, file), 'utf8').split(/\r?\n/).forEach((raw, i) => {
    if (!raw.trim() || /^\s*#/.test(raw)) return; // skip blanks and headings
    const text = raw.replace(/[*_]+/g, '');
    bookWords += (text.match(/[A-Za-zÀ-ɏ]+(?:['’][A-Za-zÀ-ɏ]+)*/g) || []).length;
    const parts = [];
    let pos = 0;
    for (const s of sentences(text)) { const at = text.indexOf(s, pos); parts.push({ at, s }); pos = at + s.length; }
    for (const m of text.matchAll(re)) {
      const word = m[0].toLowerCase().replace(/\s+/g, ' ');
      let k = 0;
      parts.forEach((p, j) => { if (p.at <= m.index) k = j; });
      const p = parts[k] || { at: 0, s: text };
      const off = m.index - p.at;
      let sentence = p.s.slice(0, off) + '[[' + m[0] + ']]' + p.s.slice(off + m[0].length);
      if (sentence.length > 300) {
        const a = Math.max(0, off - 130), b = Math.min(sentence.length, off + m[0].length + 134);
        let cut = sentence.slice(a, b);
        if (a > 0) cut = '…' + cut.replace(/^\S*\s/, '');
        if (b < sentence.length) cut = cut.replace(/\s\S*$/, '') + '…';
        sentence = cut;
      }
      if (!found.has(word)) found.set(word, []);
      found.get(word).push({ word, ch, line: i + 1, sentence: sentence.trim(), before: k > 0 ? clip(parts[k - 1].s.trim(), 160) : '' });
    }
  });
}

const words = [...found].filter(([, u]) => u.length >= MIN_COUNT).map(([word, all]) => {
  const chapters = {};
  for (const u of all) chapters[u.ch] = (chapters[u.ch] || 0) + 1;
  const rate = (all.length * 10000) / Math.max(bookWords, 1);
  return { word, count: all.length, rate, ratio: rate / WATCH[word], uses: all, chapters };
}).sort((a, b) => b.ratio - a.ratio);

const want = words.reduce((a, w) => a + Math.min(w.count, PER_WORD), 0);
const cap = want > TOTAL ? Math.max(20, Math.floor((PER_WORD * TOTAL) / want)) : PER_WORD;
for (const w of words) {
  if (w.uses.length > cap) {
    const step = w.uses.length / cap;
    w.uses = Array.from({ length: cap }, (_, i) => w.uses[Math.floor(i * step)]);
  }
}

// The summary table (verdict columns are filled in later).
let out = '| Word | Uses | Per 10,000 words | Against a typical novel | Read |\n|---|---|---|---|---|\n';
for (const w of words) {
  const vs = w.ratio >= 1.25 ? w.ratio.toFixed(1) + '× as often' : w.ratio <= 0.8 ? 'less often' : 'about the same';
  out += `| ${w.word} | ${w.count} | ${w.rate.toFixed(1)} | ${vs} | ${w.uses.length} |\n`;
}
console.log(`${bookWords} words in ${files.length} chapters. ${words.length} watched words appear ${MIN_COUNT}+ times.\n`);
console.log(out);

// The extract: every use to judge, in reading order, numbered.
const uses = words.flatMap(w => w.uses).sort((a, b) => a.ch - b.ch || a.line - b.line);
uses.forEach((u, i) => (u.id = i + 1));
const lines = uses.map(u => `${u.id} | ch.${u.ch} L${u.line} | ${u.word}${u.before ? ' | before: ' + u.before : ''} | ${u.sentence}`);
writeFileSync(join(process.cwd(), 'overused_uses.md'), lines.join('\n') + '\n');
writeFileSync(join(process.cwd(), 'overused_data.json'), JSON.stringify({
  bookWords,
  words: words.map(w => ({ word: w.word, count: w.count, rate: w.rate, ratio: w.ratio, read: w.uses.length, chapters: w.chapters })),
  uses,
}));
console.log(`${uses.length} uses written to overused_uses.md (${Math.ceil(uses.length / 50)} batches of 50).`);
```

Run: `node overused_extract.mjs` (add any banned words from the style guide as quoted arguments).

The script prints the summary table and writes two files:

- `overused_uses.md` — one line per use: `id | ch.N Lline | word | before: previous sentence | the sentence with the use marked [[like this]]`
- `overused_data.json` — the same data for the tally script in step 4

### 3. Judge every use, 50 at a time

Read `overused_uses.md` 50 lines at a time (use offset/limit). Do not read chapter files; each line carries the context you need.

For each line decide whether the marked word is load-bearing in that sentence:

- **keep** — load-bearing. Taking it out changes the meaning, a fact, or the logic (a real contrast, condition, cause, time order, limit or degree). Also keep it inside dialogue, or in a strongly voiced first-person narrator, where it is how that person talks.
- **cut** — not load-bearing. The sentence says the same thing without it, needing at most a trivial tidy of the grammar. Typical cases: a hedge, a throat-clearing opener, an intensifier that adds no real degree, a contrast word where nothing is being contrasted, "began to" before an action that simply happens.
- **maybe** — a judgement call. It adds a little emphasis or rhythm the author may or may not want.

Rules for judging:

- Judge each use on its own sentence. Never mark a word "cut" just because it is common in the book.
- "but," "so," "then," "only" and "still" usually carry logic. Mark them "cut" only when the sentence truly loses nothing.
- Use the "before" sentence to decide whether a contrast or sequence word is doing its job.
- Respect `style_guide.md`: if it allows or bans a word outright, say so in the report instead of judging each use.
- Do not propose replacement wording.

After each batch of 50, append the verdicts to `overused_verdicts.txt`, one per line, in this exact form (the reason is at most 10 words on what the word does, or why nothing is lost):

```
12 | cut | hedge; the sentence is already uncertain
13 | keep | real contrast with the sentence before
14 | maybe | adds emphasis only
```

Write the batch to the file before reading the next one, so nothing is held in memory across the book. Every id must get a verdict.

### 4. Tally with a script

Write `overused_tally.mjs` to the project root and run it. It joins the verdicts to the uses and writes the report, so you do not re-read your own verdicts:

```javascript
import { readFileSync, writeFileSync } from 'fs';

const data = JSON.parse(readFileSync('overused_data.json', 'utf8'));
const verdicts = new Map();
for (const l of readFileSync('overused_verdicts.txt', 'utf8').split(/\r?\n/)) {
  const m = l.match(/^\s*(\d+)\s*\|\s*(keep|cut|maybe)\s*\|?\s*(.*)$/i);
  if (m) verdicts.set(Number(m[1]), { v: m[2].toLowerCase(), why: m[3].trim() });
}
const show = s => s.replace(/\[\[(.+?)\]\]/, '**$1**');
const pct = (n, d) => (d ? Math.round((n * 100) / d) + '%' : '—');

const stats = data.words.map(w => {
  const judged = data.uses.filter(u => u.word === w.word && verdicts.has(u.id));
  const of = v => judged.filter(u => verdicts.get(u.id).v === v);
  return { w, judged, cut: of('cut'), maybe: of('maybe'), keep: of('keep') };
});

const md = ['# Overused Words', '',
  `The manuscript was searched for the words writers most often lean on; ${data.words.length} of them appear five times or more. Each use was then read in its sentence and sorted: **doing work** (the sentence would change without it), **could go** (the sentence says the same without it), or **your call** (a little emphasis or rhythm).`, '',
  '## Summary', '',
  '| Word | Uses | Per 10,000 words | Against a typical novel | Read | Could go | Your call | Doing work |',
  '|---|---|---|---|---|---|---|---|'];
for (const s of stats) {
  const vs = s.w.ratio >= 1.25 ? s.w.ratio.toFixed(1) + '× as often' : s.w.ratio <= 0.8 ? 'less often' : 'about the same';
  md.push(`| ${s.w.word} | ${s.w.count} | ${s.w.rate.toFixed(1)} | ${vs} | ${s.judged.length} | ${s.cut.length} (${pct(s.cut.length, s.judged.length)}) | ${s.maybe.length} | ${s.keep.length} |`);
}
const sampled = data.words.some(w => w.read < w.count);
md.push('', `"Against a typical novel" uses rough ballpark rates and is only there to rank the words; the verdicts are what matter.${sampled ? ' For the commonest words an even sample across the book was read rather than every use, so their figures are estimates for the whole book.' : ''} A word that is doing work in most places is not a problem just because it is frequent.`, '', '## Word by Word', '');

for (const s of stats.slice().sort((a, b) => b.cut.length - a.cut.length)) {
  const top = Object.entries(s.w.chapters).sort((a, b) => b[1] - a[1]).slice(0, 3).map(([c, n]) => `ch.${c} (${n})`).join(', ');
  md.push(`### ${s.w.word}`, '', `${s.w.count} uses. Of ${s.judged.length} read: ${s.cut.length} could go, ${s.maybe.length} your call, ${s.keep.length} doing work. Most in ${top}.`, '');
  const list = (title, items, max) => {
    if (!items.length) return;
    md.push(`**${title}**`, '');
    for (const u of items.slice(0, max)) {
      const why = verdicts.get(u.id).why.replace(/[_*]/g, '');
      md.push(`- ch.${u.ch}, line ${u.line}: ${show(u.sentence)}${why ? ` _(${why})_` : ''}`);
    }
    if (items.length > max) md.push(`- …and ${items.length - max} more.`);
    md.push('');
  };
  list('Could go', s.cut, 60);
  list('Your call', s.maybe, 15);
  list('Doing work (examples)', s.keep, 5);
}
const missed = data.uses.length - verdicts.size;
if (missed > 0) md.push('---', `_${missed} uses have no verdict and are not counted above._`, '');
writeFileSync('overused_words.md', md.join('\n'));
console.log(`overused_words.md written. ${verdicts.size} of ${data.uses.length} uses judged.` + (missed > 0 ? ` MISSING ${missed}.` : ''));
```

If the script reports missing verdicts, find the ids that are absent, judge them, append them, and run it again.

### 5. Clean up and report

Delete `overused_extract.mjs`, `overused_tally.mjs`, `overused_data.json`, `overused_uses.md` and `overused_verdicts.txt`.

Tell the user:

- Which words are most overused and how many uses of each could go
- Which frequent words turned out to be doing work nearly everywhere (so they can stop worrying about them)
- Any chapters where the cuttable uses cluster
- That the report quotes each sentence with its chapter and line, and that nothing in the manuscript was changed

## Handling $ARGUMENTS

- One or more words (e.g., `/overused suddenly "of course"`) — add them to the watch list and report only on those words
- A chapter number (e.g., `/overused 12`) — judge only the uses in that chapter (filter `overused_uses.md` by `ch.12`)
- No arguments — the full watch list across the whole book

$ARGUMENTS
