# Proofing Check

A mechanical proofing pass: doubled words, spacing, quotation marks that do not pair up, words spelled or hyphenated two ways, names that look like typos, and mixed dash and ellipsis styles. Output to `proofing_check.md`.

This command is done entirely by a script. No manuscript text passes through the conversation. It finds things worth a look; it does not replace a human proofreader, and it does not check grammar or meaning.

## Steps

### 1. Check prerequisites

`chapters/` must exist. If not, tell the user to run `/split` first.

### 2. Write and run the script

Write `proofread.mjs` to the project root:

```javascript
import { readFileSync, readdirSync, writeFileSync } from 'fs';
import { join } from 'path';

const dir = join(process.cwd(), 'chapters');
const files = readdirSync(dir)
  .filter(f => /^chapter\d+\.(txt|md)$/.test(f))
  .sort((a, b) => parseInt(a.match(/\d+/)[0]) - parseInt(b.match(/\d+/)[0]));
if (!files.length) { console.error('No chapter files found. Run /split first.'); process.exit(1); }

const WORD_RE = /[A-Za-zÀ-ɏ]+(?:['’][A-Za-zÀ-ɏ]+)*/g;
const lines = []; // { ch, line, text } for body lines
const toks = [];  // { w, lw, ch, line, mid } where mid = not the first word of a sentence
for (const file of files) {
  const ch = parseInt(file.match(/\d+/)[0]);
  readFileSync(join(dir, file), 'utf8').split(/\r?\n/).forEach((raw, i) => {
    if (!raw.trim() || /^\s*#/.test(raw)) return;
    const text = raw.replace(/\s?\[\[[^\]]*\]\]\(#[^)]*\)/g, '');
    lines.push({ ch, line: i + 1, text });
    for (const m of text.matchAll(WORD_RE)) {
      const before = text.slice(0, m.index).replace(/[\s"“”‘’'*_(\[]+$/, '');
      toks.push({ w: m[0], lw: m[0].toLowerCase().replace(/’/g, "'"), ch, line: i + 1, mid: before.length > 0 && !/[.!?:…—–-]$/.test(before) });
    }
  });
}

const num = n => n.toLocaleString('en-US');
const ref = (ch, line) => `ch.${ch}, line ${line}`;
function snippet(text, at, len, pad = 45) {
  const a = Math.max(0, at - pad), b = Math.min(text.length, at + len + pad);
  let s = text.slice(a, b);
  if (a > 0) s = '…' + s.replace(/^\S*\s/, '');
  if (b < text.length) s = s.replace(/\s\S*$/, '') + '…';
  return s.trim();
}

const md = ['# Proofing Check', '', `Mechanical checks by script on ${num(toks.length)} words in ${files.length} chapters. Each item is something to look at, not necessarily an error.`, ''];
const section = (title, intro, items, cap = 40) => {
  md.push(`## ${title}`, '', items.length ? `${intro} **${num(items.length)}** found${items.length > cap ? `; the first ${cap} are listed` : ''}.` : `${intro} None found.`, '');
  md.push(...items.slice(0, cap));
  if (items.length) md.push('');
};
const scan = (re, keep) => {
  const out = [];
  for (const l of lines) for (const m of l.text.matchAll(re)) if (!keep || keep(m)) out.push(`- ${ref(l.ch, l.line)}: "${snippet(l.text, m.index, m[0].length, 30)}"`);
  return out;
};

const DOUBLE_OK = new Set(['had', 'that', 'her', 'very', 'so', 'no', 'bye', 'ha', 'oh', 'ho', 'now', 'there', 'well', 'far', 'more', 'again', 'is', 'do']);
section('Doubled Words', 'The same word twice in a row ("the the").', scan(/\b([A-Za-z']+)\s+\1\b/gi, m => !DOUBLE_OK.has(m[1].toLowerCase())));
section('Spacing', 'Two spaces inside a sentence, or a space before punctuation.', scan(/\S {2,}\S|\S +[,;:!?](?=\s|$)|\S +\.(?=\s|$)/g, m => !/\.\s+\./.test(m[0]) && !/[.…]\s+\.$/.test(m[0])));
section('Missing Space After Punctuation', 'A comma, full stop or similar with a letter straight after it.', scan(/[a-z][,;:!?][A-Za-z]|[a-z]{2}\.[A-Z][a-z]/g));

// Quotation marks
let straight = 0, curly = 0;
for (const l of lines) { straight += (l.text.match(/"/g) || []).length; curly += (l.text.match(/[“”]/g) || []).length; }
const unbalanced = [];
lines.forEach((l, i) => {
  const open = (l.text.match(/“/g) || []).length, close = (l.text.match(/”/g) || []).length, st = (l.text.match(/"/g) || []).length;
  const next = lines[i + 1];
  // A speech that runs into the next paragraph is left open on purpose.
  const continues = next && next.ch === l.ch && /^\s*["“]/.test(next.text);
  if ((open > close && !continues) || close > open || (st % 2 === 1 && !continues)) unbalanced.push(`- ${ref(l.ch, l.line)}: "${snippet(l.text, 0, 0, 70)}"`);
});
md.push('## Quotation Marks', '', `${num(curly)} curly marks (“ ”) and ${num(straight)} straight marks (").${curly && straight ? ' **Both styles are in use; pick one.**' : ''}`, '');
section('Unbalanced Quotation Marks', "Paragraphs where opening and closing marks don't pair up.", unbalanced);

// Spelling variants
const VARIANTS = [
  ['grey', 'gray'], ['okay', 'ok', 'o.k.'], ['toward', 'towards'], ['among', 'amongst'], ['while', 'whilst'], ['all right', 'alright'], ['judgment', 'judgement'],
  ['traveled', 'travelled'], ['traveling', 'travelling'], ['canceled', 'cancelled'], ['leaned', 'leant'], ['learned', 'learnt'], ['dreamed', 'dreamt'], ['burned', 'burnt'], ['spelled', 'spelt'],
  ['color', 'colour'], ['favor', 'favour'], ['honor', 'honour'], ['neighbor', 'neighbour'], ['behavior', 'behaviour'], ['center', 'centre'], ['theater', 'theatre'],
  ['realize', 'realise'], ['recognize', 'recognise'], ['apologize', 'apologise'], ['organize', 'organise'], ['defense', 'defence'],
  ['anymore', 'any more'], ['forever', 'for ever'], ['onto', 'on to'], ['backward', 'backwards'], ['forward', 'forwards'], ['afterward', 'afterwards'], ['cozy', 'cosy'], ['mom', 'mum'], ['t-shirt', 'tee shirt', 'tshirt'], ['email', 'e-mail'],
];
const all = lines.map(l => l.text).join('\n');
const count = p => (all.match(new RegExp(`(?<![A-Za-z-])${p.replace(/[.]/g, '\\.').replace(/ /g, '\\s+')}(?![A-Za-z-])`, 'gi')) || []).length;
const mixed = [];
for (const set of VARIANTS) {
  const c = set.map(v => [v, count(v)]).filter(([, n]) => n);
  if (c.length > 1) mixed.push(`- ${c.map(([v, n]) => `**${v}** ×${n}`).join(', ')}`);
}
const stems = new Map();
for (const w of (all.match(/\b[a-z]{3,}i[sz](?:e|es|ed|ing)\b/gi) || []).map(w => w.toLowerCase())) {
  const m = w.match(/^(.*i)([sz])(e|es|ed|ing)$/);
  if (!stems.has(m[1])) stems.set(m[1], new Set());
  stems.get(m[1]).add(m[2]);
}
for (const [stem, forms] of stems) if (forms.size > 1 && !mixed.some(x => x.includes(stem))) mixed.push(`- **${stem}se** and **${stem}ze** forms are both used`);
section('Spelling Variants', 'Words spelled more than one way. Some pairs differ in meaning ("on to" and "onto"), so check before changing.', mixed);

// Hyphenation variants
const hyph = new Map();
for (const m of all.matchAll(/\b[A-Za-z]{2,}-[A-Za-z]{2,}\b/g)) hyph.set(m[0].toLowerCase(), (hyph.get(m[0].toLowerCase()) || 0) + 1);
const wordCount = new Map();
for (const k of toks) wordCount.set(k.lw, (wordCount.get(k.lw) || 0) + 1);
const hy = [];
for (const [h, n] of hyph) {
  const closed = wordCount.get(h.replace('-', '')) || 0, open = count(h.replace('-', ' '));
  if (closed) hy.push(`- **${h}** ×${n} and **${h.replace('-', '')}** ×${closed}`);
  else if (open >= 2 && n >= 2) hy.push(`- **${h}** ×${n} and **${h.replace('-', ' ')}** ×${open} (two words is right in some positions)`);
}
section('Hyphenation Variants', 'The same compound written with and without a hyphen.', hy);

// Names one letter apart. A name is a word that is nearly always capitalised mid-sentence.
const caps = new Map(), lower = new Map();
for (const k of toks) {
  if (!k.mid) continue;
  if (/^[A-ZÀ-Þ]/.test(k.w)) caps.set(k.lw, (caps.get(k.lw) || 0) + 1);
  else lower.set(k.lw, (lower.get(k.lw) || 0) + 1);
}
const names = [...caps].filter(([w, n]) => w.length >= 5 && !w.includes("'") && n > (lower.get(w) || 0) * 4);
function editDistance1(a, b) {
  if (a === b || Math.abs(a.length - b.length) > 1) return false;
  let i = 0;
  while (i < a.length && i < b.length && a[i] === b[i]) i++;
  if (a.length === b.length) return a.slice(i + 1) === b.slice(i + 1) || (a[i] === b[i + 1] && a[i + 1] === b[i] && a.slice(i + 2) === b.slice(i + 2));
  const [s, l] = a.length < b.length ? [a, b] : [b, a];
  return s.slice(i) === l.slice(i + 1);
}
const nameIssues = [];
const cap = s => s[0].toUpperCase() + s.slice(1);
for (let i = 0; i < names.length; i++) for (let j = i + 1; j < names.length; j++) {
  const [a, an] = names[i], [b, bn] = names[j];
  if (!editDistance1(a, b) || a + 's' === b || b + 's' === a) continue;
  const [rare, rn, usual, un] = an <= bn ? [a, an, b, bn] : [b, bn, a, an];
  if (rn * 4 > un) continue; // both common: probably two different names
  const where = toks.find(k => k.lw === rare);
  nameIssues.push(`- **${cap(rare)}** ×${rn} (first at ${ref(where.ch, where.line)}) looks like **${cap(usual)}** ×${un}`);
}
section('Possible Name Typos', 'Names one letter apart, where one is far rarer than the other.', nameIssues);

// Dashes and ellipses
const c2 = re => (all.match(re) || []).length;
const styles = {
  Dashes: { 'em dash (—)': c2(/—/g), 'en dash (–)': c2(/–/g), 'double hyphen (--)': c2(/--/g), 'spaced hyphen ( - )': c2(/ - /g) },
  Ellipses: { 'ellipsis character (…)': c2(/…/g), 'three dots (...)': c2(/(?<!\.)\.\.\.(?!\.)/g), 'spaced dots (. . .)': c2(/\. \. \./g) },
};
md.push('## Dashes and Ellipses', '');
for (const [label, o] of Object.entries(styles)) {
  const u = Object.entries(o).filter(([, n]) => n);
  md.push(`- **${label}:** ${u.length ? u.map(([k, n]) => `${k} ×${num(n)}`).join(', ') : 'none'}${u.length > 1 ? '. **More than one style is in use.**' : ''}`);
}
md.push('');

writeFileSync(join(process.cwd(), 'proofing_check.md'), md.join('\n'));
console.log(md.filter(l => l.startsWith('## ') || /found|None found|marks|\*\*Dashes|\*\*Ellipses/.test(l)).join('\n'));
```

Run: `node proofread.mjs`

### 3. Report

The script prints a one-line count per section. Relay those counts to the user and point them to `proofing_check.md` for the lines. Do not read the report back in full and do not open chapter files to "verify" matches: the report cites chapter and line for the author to check.

If `style_guide.md` settles one of the findings (for example it says to use em dashes, or British spelling), say which variant the guide prefers.

### 4. Tell the user how to re-run

Do NOT delete `proofread.mjs`. Tell the user:

> The proofing script has been saved as `proofread.mjs`. To re-check after edits without using tokens, run `/split` (or `node split_chapters.mjs`) and then:
> ```
> node proofread.mjs
> ```

$ARGUMENTS
