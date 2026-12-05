# Sentence Habits

Report how the sentences are built: the words they open with, runs of the same opening, clusters of "But" and "And", and stock constructions like "began to" and "as if". Output to `sentence_habits.md`.

Everything is counted by a script. No manuscript text passes through the conversation, and nothing here is a fault on its own. `/overused` covers repeated words; this covers repeated shapes.

## Steps

### 1. Check prerequisites

`chapters/` must exist. If not, tell the user to run `/split` first.

### 2. Write and run the script

Write `sentence_habits.mjs` to the project root:

```javascript
import { readFileSync, readdirSync, writeFileSync } from 'fs';
import { join } from 'path';

const dir = join(process.cwd(), 'chapters');
const files = readdirSync(dir).filter(f => /^chapter\d+\.(txt|md)$/.test(f))
  .sort((a, b) => parseInt(a.match(/\d+/)[0]) - parseInt(b.match(/\d+/)[0]));
if (!files.length) { console.error('No chapter files found. Run /split first.'); process.exit(1); }

const CONJ = new Set(['but', 'and', 'so', 'then', 'yet', 'or', 'because', 'still']);
const CONSTRUCTIONS = [
  ['began to / started to', /\b(?:began|begun|begin|begins|started|start|starts) to \w+/gi],
  ['seemed to / appeared to', /\b(?:seemed|seems|appeared|appears) (?:to|as if|as though|like)\b/gi],
  ['there was / there were', /\bthere (?:was|were|is|are) /gi],
  ['as if / as though', /\bas (?:if|though)\b/gi],
  ['found himself / herself / myself', /\bfound (?:himself|herself|myself|themselves|ourselves|itself)\b/gi],
  ['could not help but', /\b(?:could not|couldn['’]t|cannot|can['’]t) help (?:but|\w+ing)\b/gi],
  ['for a moment / a moment later', /\b(?:for a (?:long |brief |short )?moment|a moment later|after a moment|in that moment|at that moment)\b/gi],
  ['suddenly / all at once', /\b(?:suddenly|all at once|all of a sudden|without warning)\b/gi],
  ['the fact that', /\bthe fact that\b/gi],
  ['in order to', /\bin order to\b/gi],
  ['of course', /\bof course\b/gi],
  ['and then', /\band then\b/gi],
  ['it was … that / who', /\bit (?:was|is) [^.!?;]{3,40}? (?:that|who) /gi],
  ['not only … but', /\bnot only\b[^.!?]{3,80}\bbut\b/gi],
  ['turned to / turned and', /\bturned (?:to|and|back|around|away)\b/gi],
  ['looked at / glanced at', /\b(?:looked|glanced|stared|gazed) (?:at|up|down|over|back|away)\b/gi],
  ['nodded / shrugged / sighed', /\b(?:nodded|shrugged|sighed|frowned|grinned|smirked)\b/gi],
  ['took a breath / let out a breath', /\b(?:took|drew|let out|released|held) (?:a|his|her|my|their) (?:deep |long |slow |shaky )?breath\b/gi],
  ['opening with an -ing phrase', /(?:^|[.!?]["”’']?\s+)["“‘']?[A-Z][a-z]+ing\b[^.!?,]{3,60},/g],
];

const chapters = files.map(f => {
  const n = parseInt(f.match(/\d+/)[0]);
  const lines = readFileSync(join(dir, f), 'utf8').split(/\r?\n/);
  return { n, lines, words: lines.join(' ').split(/\s+/).filter(Boolean).length };
});

const sents = [], paras = [];
let words = 0;
for (const c of chapters) c.lines.forEach((raw, i) => {
  const text = raw.trim();
  if (!text || (i === 0 && /^#/.test(text))) return;
  words += text.split(/\s+/).length;
  text.split(/(?<=[.!?…]["”’']?)\s+(?=["“‘']?[A-Z])/).filter(s => s.trim()).forEach((p, k) => {
    const first = (p.replace(/^[\s"“”‘’'*_(\[—–-]+/, '').match(/^[A-Za-z]+(?:['’][A-Za-z]+)?/)?.[0] ?? '').toLowerCase();
    if (!first) return;
    const s = { ch: c.n, line: i + 1, text: p, first };
    sents.push(s);
    if (k === 0) paras.push(s);
  });
});

const cap = w => w[0].toUpperCase() + w.slice(1);
const clip = (s, n = 90) => (s.length > n ? s.slice(0, n).replace(/\s+\S*$/, '') + '…' : s).replace(/\|/g, '/');
const pct = (a, b) => (100 * a / Math.max(1, b)).toFixed(1) + '%';
const runs = (list, min) => {
  const out = []; let cur = [];
  for (const s of list) {
    if (cur.length && cur[0].first === s.first && cur[0].ch === s.ch) cur.push(s);
    else { if (cur.length >= min) out.push(cur); cur = [s]; }
  }
  if (cur.length >= min) out.push(cur);
  return out.sort((a, b) => b.length - a.length);
};

let out = `# Sentence Habits\n\n${sents.length.toLocaleString()} sentences in ${words.toLocaleString()} words.\n\n`;

const open = new Map();
for (const s of sents) open.set(s.first, (open.get(s.first) ?? 0) + 1);
out += `## How Sentences Open\n\n| First word | Sentences | Share |\n|---|---:|---:|\n`;
for (const [w, n] of [...open.entries()].sort((a, b) => b[1] - a[1]).slice(0, 15)) out += `| ${cap(w)} | ${n} | ${pct(n, sents.length)} |\n`;
const pron = ['i', 'he', 'she', 'they', 'we', 'it'].reduce((a, w) => a + (open.get(w) ?? 0), 0);
out += `\n${pct(pron, sents.length)} of sentences open with a pronoun (I, he, she, they, we, it).\n\n`;

out += `## Runs of the Same Opening\n\nThree or more sentences in a row that start with the same word.\n\n`;
const so = runs(sents, 3);
out += so.length ? so.slice(0, 40).map(r => `- ch.${r[0].ch}, line ${r[0].line}: ${r.length} in a row open with "${cap(r[0].first)}": "${clip(r[0].text, 70)}"`).join('\n') + '\n' : 'None found.\n';

out += `\n## Paragraphs That Open Alike\n\nThree or more paragraphs in a row whose first word is the same.\n\n`;
const sp = runs(paras, 3);
out += sp.length ? sp.slice(0, 30).map(r => `- ch.${r[0].ch}, line ${r[0].line} to ${r[r.length - 1].line}: ${r.length} paragraphs open with "${cap(r[0].first)}"`).join('\n') + '\n' : 'None found.\n';

const conj = sents.filter(s => CONJ.has(s.first));
out += `\n## Sentences That Open With a Conjunction\n\n${conj.length} sentences (${pct(conj.length, sents.length)}) open with But, And, So, Then, Yet, Or, Because or Still.\n\n| Chapter | But | And | So | Then | Other | Per 1,000 words |\n|---|---:|---:|---:|---:|---:|---:|\n`;
for (const c of chapters) {
  const cs = conj.filter(s => s.ch === c.n); if (!cs.length) continue;
  const n = w => cs.filter(s => s.first === w).length;
  out += `| ch.${c.n} | ${n('but')} | ${n('and')} | ${n('so')} | ${n('then')} | ${cs.length - n('but') - n('and') - n('so') - n('then')} | ${(1000 * cs.length / Math.max(1, c.words)).toFixed(1)} |\n`;
}
const at = new Map(sents.map((s, i) => [s, i]));
const clusters = [];
for (let i = 0; i < conj.length;) {
  let j = i;
  while (j + 1 < conj.length && conj[j + 1].ch === conj[i].ch && at.get(conj[j + 1]) - at.get(conj[i]) < 8) j++;
  if (j - i + 1 >= 3) clusters.push(conj.slice(i, j + 1));
  i = j + 1;
}
out += `\n### Clusters\n\nThree or more within eight sentences.\n\n`;
out += clusters.length ? clusters.sort((a, b) => b.length - a.length).slice(0, 40).map(c => `- ch.${c[0].ch}, line ${c[0].line}: ${c.map(s => cap(s.first)).join(', ')}`).join('\n') + '\n' : 'None found.\n';

out += `\n## Stock Constructions\n\n| Construction | Uses | Per 10,000 words | Densest chapter |\n|---|---:|---:|---|\n`;
let detail = '';
for (const [name, re] of CONSTRUCTIONS) {
  const hits = [];
  for (const c of chapters) c.lines.forEach((raw, i) => {
    for (const m of raw.matchAll(re)) hits.push({ ch: c.n, line: i + 1, text: raw.slice(Math.max(0, m.index - 30), m.index + m[0].length + 40).trim() });
  });
  if (hits.length < 3) continue;
  const per = new Map();
  for (const h of hits) per.set(h.ch, (per.get(h.ch) ?? 0) + 1);
  const dense = [...per.entries()].map(([ch, n]) => ({ ch, n, rate: n / Math.max(200, chapters.find(c => c.n === ch).words) })).sort((a, b) => b.rate - a.rate)[0];
  out += `| ${name} | ${hits.length} | ${(10000 * hits.length / Math.max(1, words)).toFixed(1)} | ch.${dense.ch} (${dense.n}) |\n`;
  const tight = [];
  for (let i = 0; i < hits.length;) {
    let j = i;
    while (j + 1 < hits.length && hits[j + 1].ch === hits[i].ch && hits[j + 1].line - hits[i].line <= 12) j++;
    if (j - i + 1 >= 3) tight.push(hits.slice(i, j + 1));
    i = j + 1;
  }
  detail += `### ${name}\n\n` + hits.slice(0, 5).map(h => `- ch.${h.ch}, line ${h.line}: "…${clip(h.text, 110)}"`).join('\n') + '\n'
    + (tight.length ? `\nClose together: ${tight.slice(0, 8).map(t => `ch.${t[0].ch}, line ${t[0].line} to ${t[t.length - 1].line} (${t.length})`).join('; ')}.\n` : '') + '\n';
}
out += `\n## Examples\n\n${detail || 'No construction is used three times or more.\n'}`;
out += `\n## Notes\n- Counted by script. Dialogue is counted with narration, so a character who talks in a pattern will show up.\n- Sentence boundaries are found by punctuation, so an abbreviation can split a sentence in two.\n`;

writeFileSync(join(process.cwd(), 'sentence_habits.md'), out);
console.log(`Wrote sentence_habits.md: ${sents.length} sentences, ${clusters.length} conjunction clusters, ${so.length} runs of the same opening.`);
```

Run: `node sentence_habits.mjs`

### 3. Check the style guide

Read `style_guide.md` if it exists. If the author has said a habit is intended (starting sentences with "And", a narrator who says "of course"), add a line under Notes in `sentence_habits.md` saying which sections that covers. Do not remove the counts.

### 4. Report

Tell the user the three or four things that stand out: the highest share among openers, the longest run, the densest cluster, the construction with the highest rate and the chapter where it peaks. Offer `/find` for any of them. Do not suggest rewrites.

### Handling $ARGUMENTS

- `chapter N` or `chapters N-M`: tell the user the figures for those chapters only, from the report.
- A phrase in quotes: add it to `CONSTRUCTIONS` as a literal pattern and run again.

$ARGUMENTS
