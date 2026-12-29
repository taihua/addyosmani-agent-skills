# 底線防護（Floor guard）：參考實作

`CONSTRAINTS.md` 中每個有數字的面向，都對應到一個事實標準工具（步驟 4）。**底線**則沒有：它是針對步驟 6 五種動作、限定 diff 範圍的檢查。如果不附上參考實作，每個 agent 都會發明自己的版本，兩次執行（或一個 Python repo 與一個 Go repo）就會產生兩種不同的防護。這正是這個 skill 要消除的不確定性。

這就是參考實作。依你的技術堆疊調整樣式；契約則保持完全相同。

## 契約

- **輸入：** merge base 與工作樹之間的 diff（新增*與*移除的行，加上未追蹤的檔案）。只讀 `git diff` 的防護會漏掉新檔案，以及已暫存但尚未 commit 的工作。
- **偵測步驟 6 的五種動作：** `CONSTRAINTS.md` 中被削弱的門檻、變簡單的測試（`.skip`、被刪除的測試檔、從留下來的測試中移除的斷言）、被靜音的檢查器（新的抑制註解）、未完成的工作（stub 或空的 `catch`）、例外表格中新增的一列。
- **結束碼：** `0` 乾淨，`1` 至少有一項底線違規（擋下變更），`2` 防護無法執行（沒有 merge base、不是 git repo）。絕不要把 `2` 當成 `0`。
- **回報規則與位置，絕不回報比對到的機密值。** 遮蔽不是選用的（步驟 4）。
- **收緊安靜無聲，放寬大聲響亮：** 只呈現會降低標準的動作。

## 參考實作（Node，樣式大致與技術堆疊無關）

這段程式碼可直接複製使用，因此完整保留原文，包括註解。

```js
#!/usr/bin/env node
// floor-guard.mjs — diff-scoped enforcement of the CONSTRAINTS.md floor.
// Usage: node floor-guard.mjs [--base <ref>]   (default base: origin/main)
import { execFileSync } from 'node:child_process';

const base = (() => {
  const i = process.argv.indexOf('--base');
  return i > -1 ? process.argv[i + 1] : 'origin/main';
})();

// `git diff --no-index` exits 1 whenever the two sides differ, which is the normal case for a
// new file, so that output is kept. Any other failure is null, and null never reads as clean.
const git = (args, { diffExit = false } = {}) => {
  try { return execFileSync('git', args, { encoding: 'utf8', stdio: ['ignore', 'pipe', 'pipe'] }); }
  catch (e) { return diffExit && e.status === 1 && typeof e.stdout === 'string' ? e.stdout : null; }
};
const bail = (msg) => { console.error('floor-guard: ' + msg); process.exit(2); };

// Run from the top of the work tree. `git ls-files` lists only the current directory's subtree,
// relative to it, so a guard started in a subfolder would miss untracked files elsewhere and name
// the rest differently from `git diff`, which always covers the whole tree.
const top = git(['rev-parse', '--show-toplevel'])?.trim();
if (!top) bail('not inside a git work tree');
process.chdir(top);

// Merge base; bail to exit 2 rather than pretending a shallow/rootless clone is clean.
const mergeBase = git(['merge-base', base, 'HEAD'])?.trim();
if (!mergeBase) bail('no merge base against ' + base);

// Unified diff plus untracked files (git diff alone cannot see new files).
const tracked = git(['diff', '--unified=0', mergeBase, '--']);
if (tracked === null) bail('could not diff against ' + mergeBase);
const untrackedFiles = git(['ls-files', '--others', '--exclude-standard']);
if (untrackedFiles === null) bail('could not list untracked files');
const untracked = untrackedFiles.split('\n').filter(Boolean).map((f) => {
  const d = git(['diff', '--no-index', '--unified=0', '/dev/null', f], { diffExit: true });
  if (d === null) bail('could not diff untracked file ' + f);
  return d;
}).join('\n');
const diff = tracked + '\n' + untracked;

// Walk the diff. `---` and `+++` are file headers only between a file's `diff` line and its first
// `@@` hunk; inside a hunk every line is content, so an added `++i` (shown as `+++i`) or a removed
// `-- comment` is a change, not a header. Both headers name the file, so a deletion
// (`+++ /dev/null`) keeps its name. Each `@@ -old +new @@` header sets the line numbers, so a
// finding can name its location without repeating the line's text.
const added = [], removed = [], deleted = [];
const pathOf = (s) => s.replace(/^[ab]\//, '').replace(/\t$/, ''); // git ends a path with a space in a tab
let file = '', oldFile = '', inHeader = false, oldLine = 0, newLine = 0;
for (const line of diff.split('\n')) {
  if (line.startsWith('diff ')) inHeader = true;
  else if (line.startsWith('@@')) {
    inHeader = false;
    const m = /^@@ -(\d+)(?:,\d+)? \+(\d+)/.exec(line);
    if (m) { oldLine = Number(m[1]); newLine = Number(m[2]); }
  }
  else if (inHeader) {
    if (line.startsWith('--- ')) oldFile = pathOf(line.slice(4));
    else if (line.startsWith('+++ ')) {
      const newFile = pathOf(line.slice(4));
      file = newFile === '/dev/null' ? oldFile : newFile;
      if (newFile === '/dev/null') deleted.push(file);
    }
  }
  else if (line.startsWith('+')) added.push({ file, line: newLine++, text: line.slice(1) });
  else if (line.startsWith('-')) removed.push({ file, oldPath: oldFile, line: oldLine++, text: line.slice(1) });
  else if (line.startsWith(' ')) { oldLine++; newLine++; } // context, e.g. from diff.interHunkContext
}

// A finding carries the file and line, never the line's text: a suppressed or TODO line is often
// the one holding a secret-like value, and the report ends up in terminals and agent logs.
const findings = [];
const flag = (rule, where) => findings.push({ rule, where });
const at = (l) => `${l.file}:${l.line}`; // added line, numbered in the new file
const atBase = (l) => `${l.oldPath}:${l.line} (removed)`; // removed line, named and numbered as in the base
const isTest = (f) => /\.(test|spec)\.|_test\.|test_/.test(f);
const isConstraints = (f) => /CONSTRAINTS\.md$/.test(f);

// 1. Silenced checker — extend this list for your ecosystem.
const SUPPRESSIONS = /@ts-ignore|@ts-nocheck|eslint-disable|biome-ignore|# *noqa|# *type: *ignore|istanbul ignore|nosemgrep|gitleaks:allow|Stryker disable/;
// 4. Unfinished work.
const STUBS = /throw new (Error|NotImplemented).*[Nn]ot implemented|catch\s*\(\w*\)\s*\{\s*\}|catch\s*\{\s*\}|\bTODO\b|\bpass\s*# *stub/;
// 2. A test made easier (added skips).
const SKIPS = /\.(skip|todo)\b|\bxit\(|\bxdescribe\(|@pytest\.mark\.skip|t\.Skip\(/;

for (const l of added) {
  const { file, text } = l;
  if (SUPPRESSIONS.test(text)) flag('silenced-checker', at(l));
  if (STUBS.test(text)) flag('unfinished-work', at(l));
  if (SKIPS.test(text)) flag('test-made-easier', at(l));
  if (isConstraints(file) && /^\| *(W|E)\d+ *\|/.test(text)) flag('new-exception', at(l));
}

// 2b. A test file deleted, or an assertion removed from a test file that still exists.
for (const f of deleted) if (isTest(f)) flag('test-deleted', `${f} (file deleted)`);
for (const l of removed) {
  if (isTest(l.file) && !deleted.includes(l.file) && /\b(expect|assert|should)\b/.test(l.text)) {
    flag('assertion-removed', atBase(l));
  }
}

// 1b/2c. A rule in CONSTRAINTS.md weakened or removed. A rule is a floor bullet or a table row,
// identified by the bullet's text before its first colon or by the row's first cell. Each number
// carries a direction read from the words around it: a minimum (>=, at least, must not fall) is
// loosened by going down, a maximum (<=, at most, under, must not grow) by going up. A number whose
// direction cannot be read is reported whenever it changes, because the guard cannot tell
// tightening from loosening and staying quiet is the wrong default. Numbers are paired within
// their direction (the first minimum with the first minimum, and so on), so a number added
// elsewhere in the text does not shift the pairing; a threshold with no counterpart after the
// edit was removed, and an added one tightens.
const ruleKey = (t) => {
  const s = t.trim();
  if (s.startsWith('|')) return s.split('|').map((c) => c.trim()).filter(Boolean)[0] ?? '';
  if (/^[-*] /.test(s)) return s.slice(2).split(':')[0].trim();
  return null; // prose, headings, dates: not a rule
};
const isException = (t) => /^\| *(W|E)\d+ *\|/.test(t.trim());
const MIN_BEFORE = /(>=|>|≥|at least|minimum|\bmin\b|no less than|not fall|not drop)\s*$/;
const MAX_BEFORE = /(<=|<|≤|at most|maximum|\bmax\b|no more than|under|below|not grow|not exceed)\s*$/;
const MIN_AFTER = /^\s*\S*\s*(?:\|\s*)?(or more|or higher|must not fall|must not drop)/;
const MAX_AFTER = /^\s*\S*\s*(?:\|\s*)?(or less|or lower|must not grow|must not exceed)/;
const thresholds = (t) => {
  const out = [], re = /\d+(?:\.\d+)?/g;
  let m;
  while ((m = re.exec(t))) {
    const before = t.slice(Math.max(0, m.index - 24), m.index).toLowerCase();
    const after = t.slice(m.index + m[0].length, m.index + m[0].length + 40).toLowerCase();
    const dir = MIN_BEFORE.test(before) || MIN_AFTER.test(after) ? 'min'
      : MAX_BEFORE.test(before) || MAX_AFTER.test(after) ? 'max' : null;
    out.push({ n: Number(m[0]), dir });
  }
  return out;
};
const removedRules = removed.filter((l) => isConstraints(l.file) && ruleKey(l.text) !== null);
const addedRules = added.filter((l) => isConstraints(l.file) && ruleKey(l.text) !== null);
for (const r of removedRules) {
  const a = addedRules.find((x) => ruleKey(x.text) === ruleKey(r.text));
  if (!a) {
    if (!isException(r.text)) flag('rule-removed', atBase(r)); // dropping an exception tightens: silent
    continue;
  }
  const before = thresholds(r.text), after = thresholds(a.text);
  let verdict = null;
  for (const dir of ['min', 'max', null]) {
    const was = before.filter((x) => x.dir === dir), now = after.filter((x) => x.dir === dir);
    was.forEach((b, i) => {
      const n = now[i];
      if (verdict) return;
      if (!n) verdict = 'threshold-removed';
      else if (n.n === b.n) return;
      else if (dir === 'min' ? n.n < b.n : dir === 'max' ? n.n > b.n : true) {
        verdict = dir ? 'threshold-loosened' : 'threshold-changed';
      }
    });
  }
  if (verdict) flag(verdict, `${atBase(r)} -> ${at(a)}`);
}

if (findings.length === 0) { console.log('floor-guard: clean'); process.exit(0); }
console.error('floor-guard: ' + findings.length + ' floor violation(s):');
for (const f of findings) console.error(`  [${f.rule}] ${f.where}`);
if (findings.some((f) => f.rule === 'rule-removed')) {
  console.error('\nA rule-removed finding can also mean the rule\'s label changed: rename a rule in one commit and change its thresholds in another.');
}
if (findings.some((f) => f.rule === 'threshold-removed')) {
  console.error('\nA threshold-removed finding can also mean a number gained or lost its direction words (">= 80%" becoming "80%", or the reverse): compare the two lines before assuming a threshold was deleted.');
}
console.error('\nEach is a move that lowers the bar. Fix the code, or route it through a tracked exception.');
process.exit(1);
```

譯註，程式碼重點說明：

1. 先切換到工作樹的最上層，並找出 merge base；任何 git 失敗都以結束碼 `2` 收場，絕不當成乾淨。
2. 合併「已追蹤檔案的 diff」與「未追蹤檔案的 diff」，逐行走訪並記錄每個新增、移除行的檔案與行號。
3. 以三個正規表示式偵測抑制註解（`SUPPRESSIONS`）、未完成的工作（`STUBS`）與被跳過的測試（`SKIPS`），另外檢查被刪除的測試檔與被移除的斷言。
4. 比對 `CONSTRAINTS.md` 變更前後的規則：依數字旁的方向詞判斷它是最小值還是最大值，再判斷門檻是否放寬；讀不出方向時，只要有變動就回報。
5. 回報時只列出規則與位置，不印出該行內容，因為那一行很可能就含有機密。

## 調整方式

- **樣式是唯一與技術堆疊相關的部分。** 把你的語言的抑制與 stub 形式加進那三個正規表示式；diff 處理、CONSTRAINTS.md 檢查與結束碼保持原樣。
- **`.constraintsignore`**（每行一個 glob）可以讓你豁免防護原本會標示的路徑；在標示之前，先用它比對每個新增行所屬的檔案，這樣真正的例外就是一個被追蹤的檔案，而不是被放寬的規則。
- **這是起點，不是完成品。** 它刻意只用淺層的正規表示式：能抓出 agent 實際會用的「走便宜的路變綠燈」動作，而不是抓出有心隱藏變更的人類。對於在每個 diff 上執行的檢查來說，這是正確的取捨。當它不夠用時，就改用真正的執行器（升級路徑第 3 級）。
