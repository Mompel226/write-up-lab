# Write-Up Lab — the spec every station and tool follows

A site that teaches students who know almost nothing to write a lab report, then an IB Internal Assessment,
then an IB Extended Essay — **one part at a time**. Built for Dr Daniel Mompel Riera's Biology classes at
NLCS Jeju. **The students are Korean and learn in English**: short sentences, one idea each, the examined word
rather than the everyday one, visual examples wherever something can be shown.

Read first: `docs/lab-reports/BRIEF.md` (Phase 1 history; its corrections to Daniel's documents still hold),
`docs/lab-reports/RESEARCH-cambridge.md` and `docs/lab-reports/RESEARCH-ib.md` (the facts, with page
numbers), and Daniel's own guides in `docs/lab-reports/source-text/` (his voice and examples — but where the
BRIEF lists a correction, the correction wins). The IB Biology guide's full text is
`docs/lab-reports/source-text/ib-biology-guide-2025.txt`.

**The reference station is `js/stations/variables.js`.** Read it before writing anything. Match its shape,
density and tone.

## Files — who owns what
- Core files (`index.html`, `css/app.css`, `js/core.js`, `js/plot.js`, `js/blocks.js`, `js/quiz.js`, `js/app.js`,
  `js/specimen.js`, `js/data/*`) are shared by every station. Change them only with `node tools/check.mjs` and
  `node tools/smoke.mjs` over ALL stations afterwards.
- Each station is one file in `js/stations/`, each tool one file in `js/widgets/`; a new one also needs its
  `<script>` line in `index.html`. A new station also takes its place in `WUL.ROUTE` (`js/app.js`, the order of
  Start from zero) for every level it has: every part with IGCSE content is on the IGCSE route (Observations and
  Academic integrity joined it on 1 Oct 2026, Daniel's choice).
- A widget may add its own CSS with `WUL.css('<widget-name>', '…css…')`. Class names must start with
  `wd-<widget-name>` (e.g. `.wd-graph-doctor__grid`). Use the CSS variables from `css/app.css` (`--ink`, `--ink-2`,
  `--ink-3`, `--sheet`, `--sheet-2`, `--edge`, `--rule`, `--rule-2`, `--red`, `--red-2`, `--red-wash`, `--green`,
  `--green-wash`, `--blue`, `--blue-wash`, `--plum`, `--plum-wash`, `--ee`, `--ee-wash`, `--ext`, `--ext-wash` (the one
  extension violet: only for something beyond the IB guide, 27 Nov 2026), `--amber`, `--amber-wash`,
  `--lvl`, `--lvl-wash`, `--hl`, `--hl-soft`, `--p1…--p6`, `--p1k…--p6k`, `--serif`, `--sans`, `--mono`,
  `--hand`, `--r`, `--shadow`, `--shadow-sm`) so light and dark themes both work. Reusable classes: `.sheet`,
  `.sheet--vis`, `.btn`, `.btn--go`, `.btn--ghost`, `.seg` (segmented buttons with aria-pressed), `.wd-panel`,
  `.wd-row`, `.wd-k`, `.wd-out`, `.chip`, `.chips`, `.fb .fb--ok/.fb--no`, `.hint`, `table.dt`.

- Signing in, saving and homework (3 Oct 2026): `js/track.js` (what a pupil did in each part, and
  `WUL.partsManifest()`), `js/account.js` (sign-in, saving to the labs' Apps Script, homework), `js/config.js`
  (the script's address and the Google client id, by hand), `js/signin.js` (a COPY of `labs-shared/signin.js`, made
  by `check.mjs --stamp`: never edit it here) and `data/parts.json` (written by `check.mjs --stamp`). See
  "Saving and homework" below.

## Help for some pupils, and the redo (Daniel, 8 Oct 2026)
- **The accommodation**, set by the teacher for a pupil (the labs script's Students tab; atlas couplings C106):
  `writeup.mine` says `acc`, `js/account.js` keeps it in `WUL.hw.acc`, and `js/quiz.js` then shows, after the SECOND
  wrong check of a question (a different answer from the last wrong one; a Check with nothing ticked or placed is no
  try, and says so), why that pupil's own choices are wrong (multi: the options ticked wrongly; sort: the
  items in a wrong group; spot: the phrases marked that are fine; order and build: the question's `why`). Never after
  the first wrong check, never for anyone else ("if I'm a lazy student … I click, I get the explanation"). `choose`
  explains every click already, for everyone, as before.
- **Redo the ones you missed**: the end of a test offers the questions not right at the first check, again, as
  practice (`opts.practice`): no `onAnswer`, no `recordScore`, no `onDone`, so nothing is recorded or sent, and the
  homework count does not move. The redo and its "Back to all the questions" run in the set's own level. Proof: `node tools/accommodation.mjs` (server on :8830).

## Saving and homework (Daniel, 3 Oct 2026)
"When I set homework, this is also something I can set, and that is tracked in the spreadsheet." A teacher sets
**whole parts** (never a step inside one) from the labs' teacher page, beside lab stations and Bio English sets.
- **One standard for everyone, no level to choose**: "they have to do all of the questions, even the IB, because even
  if they're IGCSE students, it's important for them to understand what they need to do at IB level." A part is
  FINISHED when every red pen it has is done (each level's version: every mistake found) and every question in its
  test is answered (all levels together; an answer shown after three tries counts as answered, not as right first
  time). What finishing takes is the part's `units` in `data/parts.json`: its red-pen marks plus its questions.
- **Recorded, shown to the teacher, never needed**: Learn steps opened, Mistakes to avoid opened, Go further panels
  opened. **Never recorded**: keyword cards ("swapping the cards might be very misguiding": a pupil who knows a word
  does not turn its card) and time of any kind.
- Each part's record carries its fingerprint `v` (`WUL.partV`: its questions' prompts, options and answers, and its
  red pens' mark keys; never a `why`). Rewording a question or changing which option is right, or adding or removing
  a red-pen mark, starts that part again for everybody, here and in the spreadsheet; a better `why`, a new Learn
  step or a trap does not. What restarts is the letters: since 8 Oct 2026 the labs script keeps the most of the part a
  pupil ever finished (`x`, `_wuBest_`), so homework, the tab's Parts finished and the teacher page's Write-Up view never
  go backwards after a rewrite. After any change, `node tools/check.mjs --stamp` rewrites `data/parts.json`; push it with
  the change, or the spreadsheet scores against the old list.
- **A reword that asks the same thing keeps the records** (7 Oct 2026, the practice-questions audit: 103 questions got
  new wrong options and 0 of 23 parts changed `v`). When only the options' words (and their `why`) change, first
  copy `js/stations/` to `<folder>/js/stations/`, then edit, then run `node tools/keep-records.mjs --was <folder>`
  (it reports) and again with `--write`: the part gets `keepV: { v, now }`, and `WUL.partV` gives the old `v` while
  the part reads exactly as declared. Then `node tools/check.mjs --stamp`. Anything else (a question, which option is
  right, the number of options, a red pen) still starts the part again: tell Daniel first. To reword a kept part
  again, take its `keepV` out, reword, and run the tool with the files from before this edit. On a QUESTION,
  `keep: true` means "show the options in the order written" (`js/quiz.js`); the part's mark is `keepV`. The rules
  for every site: `Biology Hub/docs/QUESTION-STANDARD.md`.
- A homework part shows a banner (what finishing takes, and where the pupil is) and its Test yourself opens on a
  **Homework** set: every question not yet answered, from every level, IB ones tagged. The home page lists the
  homework; `#/hw/<id>` is the page the Classroom post links to. Colours are the labs' key: red not started, orange
  part done (`--ee`, Bio English's #B45309), green done; the words always say it too.
- Saving follows the labs (memory labs-save-on-their-own): two minutes after the last change, at once when a
  homework part is finished, when the page is left, and at sign-in (the records come back first, then this
  browser's work goes). A second account on the same computer never gets the first one's work.
- **An expired sign-in** (6 Oct 2026, Daniel: homework "saved" on the pupil's screen, "not started" in his data). Google's
  sign-in lasts an hour. When Google will not renew it without a click, the card says "not sent yet: sign in again" in
  red with Google's button beside it (also on a phone), a message says it once, and the homework page says to sign in
  instead of "Loading". One press of the button (the same pupil), or a sign-in on the hub in another tab, sends
  everything waiting. The card says "saved for your teacher ✓" only when nothing waits. Proof, from the Biology Hub
  folder: `node tools/signin-runs-out.mjs`.
- **The labs script's own pass** (the same evening, Daniel: synced "no matter what"): while Google's sign-in is fresh the
  page gets a 30-day pass from the labs script (`SI.passFrom`), and `writeup.save` and `writeup.mine` carry it
  (`sendCreds`), so a pupil signed in days ago still saves with nothing to press. "Sign in again" only with no good pass.
- The server side is the labs script (`hubs/biology-hub/apps-script/Code.gs`, "WRITE-UP LAB"): `writeup.save`,
  `writeup.mine`, the tab "📝 Write-Up Lab". Its scorer counts exactly what `WUL.partState` counts: change both.

## IB items in "Mistakes to avoid" (Daniel, 3 Oct 2026)
"Really check your IB examples to ensure that they actually align with the IB, and that the already existing
examples for IGCSE would already be enough … you're being too picky … trust what the IA and EE guides say." Checked
that day against the IB Biology guide (2025) and the EE guide (2027), item by item. The rules that came out of it:
- An item is marked IB only when the IB guide asks for MORE than the IGCSE answer gives. A rule true at every level
  (no "prove", no "human error", no over-generalising) has no `lv` and uses the IGCSE wording.
- Never demand what the guides do not ask. Uncertainties: the ± value with its unit, to an appropriate precision
  (Tool 3). Never "say where it comes from" (half a division, the last digit): teach how to work it out, never ask
  the pupil to write it. A cover page is "not needed", never a mistake. "To what extent" is one way to ask a question.
- No mark claims the guides do not make: not "would keep it out of the top band", "earns nothing", "earns the mark".
  An IB red pen's title says "N phrases need the red pen".
- IA-only items are `lv: 'i'` (relative impact, ranking weaknesses, group raw data, extensions); EE-only `lv: 'e'`.
  The EE conclusion "notes any limitations and unresolved questions" (EE guide Figure 16): never tell an EE pupil to
  keep limitations out of the conclusion.
- The hypothesis at IB: the conclusion answers the research question with processed data; then, if a hypothesis was
  stated, a sentence on whether the data support it. Never "first" or "earns nothing alone" (the guide says neither;
  Daniel, 3 Oct 2026). Since 16 Nov 2026 the site follows the IB's Biology teacher support material 2025 (copy in
  `NLCS/IB/MY LESSONS/`): a hypothesis is optional and written in words after the background (p. 72); H₀ and H₁ go with
  each test in the data analysis, "no need to state a null and alternative hypothesis at the beginning" (p. 75);
  interpretation of the data (explaining the trend, published values or models, what the uncertainties mean for the
  answer, the hypothesis) is the conclusion (p. 76, p. 79); SE only for n > 30 (p. 78); significant figures not expected
  in biology (p. 76); a dot-to-dot graph is never penalised (p. 77).

## IGCSE advice never reads as the IB's (Daniel, 16 Oct 2026)
An IB pupil read the background's "Five jobs, in about five sentences" (an IGCSE, in-class figure) as the length of the
IA background. Advice that holds only at IGCSE must say so, so an IB reader never takes it as theirs:
- Tag it `lv: 'g'` (a build block, a rule, a trap): on a part the IB also has, the page then shows a green **IGCSE**
  tag beside it (`js/app.js` step and trap tags, `js/blocks.js` `B.rules`). Or name the level in the words ("At IGCSE,
  …", "Our rule for every IGCSE table title"). Give the IB counterpart beside it, tagged IB.
- The part header shows `job` and `where` for EVERY level that differs, each with its tag (`lvLines` in `js/app.js`).
  Until 16 Oct 2026 it showed only the first level's, so IB readers met "In the Results, straight after the method"
  and "Say whether the hypothesis is supported".
- An IB rule inside a rules list is drawn with its IB tag, never hidden. Until 16 Oct 2026, 25 IB rules on
  IGCSE-first parts were invisible, so the list an IB reader saw was the IGCSE one.
- A tool on a part with IB levels gets a Version switch (above), so the IB version is one tap away.
- The home page report is the IGCSE one: the lede says so, and each tile says "This is the IGCSE version" above
  "How the IB IA / IB EE changes this".
- Never invent an IB number (a word or sentence count for one section): say what the guide says. The background is
  the research question's context, in Research design, within the 3,000 words of the whole report.
- Proof: `node tools/smoke.mjs` fails a part whose per-level `where` shows one line, or whose IB rules are hidden.

## IB hypotheses are plain; field studies change nothing on purpose (Daniel, 1 Nov 2026)
"Everything needs to be in sync, including the hub, but clearly for IGCSE, we like the students to do the scientific
background … when you write the hypothesis, you tend to omit it." An audit that day checked every IGCSE lab-report habit
the site taught at every level against the IB Biology guide (2025; printed pages) and the EE guide (2027; printed pages).
- **The hypothesis.** IGCSE keeps "If … then … because …", with a short because that points back to the background
  (`lv: 'g'`: the rule, the frames, the checklist's `bio`). At IB a reason is allowed, not required: no IA criterion
  marks a hypothesis (pp. 120–122); "State and explain predictions" is an inquiry skill (Inquiry 1, p. 32). The null
  and alternative hypotheses of a statistical test (D3.2.21, p. 100) are plain statements: no reason, and no direction
  with the usual two-tailed test. The EE guide asks for no hypothesis (a science EE usually tests one; results that do
  not support it are as valid, EE p. 67). Now: the part header's `job` per level, an IB rule, H₀/H₁ frames, the
  checklist's `hypib`, and the IB model titled "One way to write an IB hypothesis". The Statistics `why` that called a directional statement "the alternative
  hypothesis" now says the two-tailed H₁ has no direction.
- **Variables in fieldwork and databases.** An IA may select variables during fieldwork or from a database (p. 117);
  its research question may name "two correlated variables" (p. 120). The fair-test callout is IGCSE (`lv: 'g'`); the
  IB note adds fieldwork and databases (uncontrolled variables monitored; how the samples were chosen, p. 120); the
  research-question part's IB note and IA frames add the correlated and association forms. "Fair test" stays an IGCSE word.
- **Method.** Numbering every step is IGCSE (`lv: 'g'`); the IA asks for "precise procedural steps" (p. 120), the EE
  for enough detail to repeat (EE p. 67). The leftover "A report is not a set of instructions" (the report part's rules
  and a trap) is gone: see "Instructions are right too".
- **Graph lines.** "Never beyond the first and last points" is IGCSE (`lv: 'g'`, also the checklist's `gext`). Tool 3
  lists "Extrapolate and interpolate graphs" (p. 31): at IB a line of best fit may be extended as a dashed line, and the
  text says the value is extrapolated.
- **No mark claims the guide does not make.** "Human error" is still never written, but the guide's 1–2 band is
  "generic methodological weaknesses" (p. 122): the rule says it names no step, not that it earns nothing. A control
  variable "is complete" with four parts; the 5–6 band asks for methodological considerations "explained" (p. 120).
  "Why were the repeats done?" is a Cambridge exam answer (`lv: 'g'`); the IB asks pupils to "identify and justify the
  removal or inclusion of outliers" (Inquiry 2, p. 32). The question "Which control variable would earn the mark?" is
  IGCSE (`lv: 'g'`, its words unchanged).
- **Conclusion.** The IB compares with "the accepted scientific context" (p. 122): published material, published
  values, course notes or textbooks, so not only a number (the specimen's IA Conclusion tile, the IA ladder, the IGCSE
  "Our rule" note).
- **Pupils' records.** No question, option, answer or red pen changed. The two new IB items went inside existing Learn
  steps (the IB frames block, the IB variables note), so no part's fingerprint, Learn-step count or units moved, and
  `data/parts.json` is byte-identical. `lv` is not in the fingerprint (`qText` in `js/track.js`).
- **Left for Daniel** (they would restart a part, or are his call): the research-question option "The independent and
  dependent variables" (+ "or two correlated variables": options only, so `keepV` could keep the records); the
  hypothesis question "Which hypothesis has the “If … then … because …” structure…" (`lv: 'g'`, or leave); graph-paper
  rules at IB; the four-column risk table as "our rule"; the EE evaluation's "unresolved questions" (EE p. 68); the
  keywords "hypothesis" ("… with a scientific reason") and "independent variable" ("… change on purpose …"), whose
  meanings the Test System's HeartRate_Lab self-check copies word for word (`src: "write-up-lab"` in
  `0_ActiveDefault.gs`, proved by `check_self_check.py`): change both together, with one Test System paste.

## Field data and counts (Daniel, 16 Oct 2026)
"If you cannot generate an IB table using the advice … then my advice is wrong." Checked by building real IB tables
from the Y12 ecology mini IA (belt transects, counts per quadrat, probe readings); the site's examples use PRACTICE
data only (`WUL.data.shore`), never a class's species, numbers, tables or analysis (memory never-do-the-assessment).
- **A heading with no unit:** a count or a pH names the quantity only: "Number of periwinkles per quadrat", "pH".
  Cambridge mark schemes ask for units only where there are units (0610/61 November 2017 Q1(a)(i): "pH and intensity /
  minutes"; June 2023 Q1(a)(i): "number of bubbles (in 3 minutes)").
- **No ± on a count:** a count of whole organisms has no measuring instrument, so by convention its heading has no ±,
  and a note under the table says so. Its uncertainty comes from the method (the edge rule, hidden animals) and goes in
  the evaluation. Since 16 Nov 2026 an IB document does rule: the Biology teacher support material, "Stating uncertainties for counts
  (± 1) is not necessary" (p. 76), though data derived from counts (a percentage, a density) may need one. A pH from a probe
  keeps ± its last digit. The same words as the rocky-shore practical ("A count has no instrument, but two people can
  count differently").
- **Several measured variables:** one raw-data table for each (our rule), then ONE processed-data table with Mean |
  Standard deviation under each variable's spanning heading; raw data first, then processed (Tables, step `field`).
- **Field repeats:** in a transect study the transects are the repeats, n = the number of transects (not of quadrats,
  not of groups); the quadrats along one transect are positions. Linked to `measurement.js` block `replicates` and the
  keywords true replicate and pseudoreplication.
- **Means of counts:** one decimal place (our rule for counts: a count has no measuring uncertainty, so 2.4 per quadrat
  is honest); its SD has the same decimal places as the mean, as everywhere (see below).
- **The SD worked once in full** (Processing, IB step `sd`): SD = √[ Σ(x − mean)² ÷ (n − 1) ], built from the 40 °C IB
  trials in `WUL.data`: mean 74 s, Σ(x − mean)² = 120, 120 ÷ 4 = 30, √30 = 5.48 s, given as 5 s like the mean; n − 1 (=STDEV.S), not n (=STDEV.P,
  4.9 s). D2.3.4 still holds: the formula need not be memorised; the worked example shows the calculation in a report.
- **Skewed counts** (Error bars, step `skew`): an SD larger than its mean means a ± 1 SD bar would go below zero, which
  no count can do (3.0 − 5.6 = −2.6): the counts are skewed. Give the median and the IQR (a box-and-whisker plot) as
  well; Tool 3 lists both.

## A mean and its SD: the same decimal places (Daniel, 30 Oct 2026)
"Change both to the same decimal places" (the Write-Up Lab and the DMR spreadsheet). A mean and its standard deviation
(and standard error) have the SAME decimal places, the mean's: the mean keeps its own rule (no more decimal places than
the raw data; a mean of counts one), and the SD follows it. Amylase IB: 74 s, SD 5 s (5.48 before rounding); shore
counts 3.0, SD 5.6. If the SD would round to 0, give both one more decimal place (tools/check.mjs refuses an SD of 0).
Calculate with unrounded values (the t-test keeps SD² = 30). Until 30 Oct 2026 the site said "each SD one more decimal
place than its mean"; an examiner audit of the Y12 mini IA model read a mean and its SD as a pair. Why: the IB Biology
guide gives no rule (Tools: "an appropriate number of decimal places"; the IA criteria: "decimal places and
significant figures"); the workbook asks for "consistent" decimal places; science reports round the mean to the SD's
decimal place (Cole, Arch Dis Child 2015, 100: 608–609); Biology for Life, the IB site the workbook links, gives both
the raw data's precision. "SD one more" appears only in some old IB teaching slides. Left as they were (each is a
Test yourself question, and its words are the part's fingerprint): Evaluation's ranking items ("the 5.5 s SD") and its
limitation option ("8.4 s"), and Error bars' "What does =STDEV.S give?" (5.5 s, what the function returns; its `why`
now says to report 5 s). Change the Evaluation ones only on Daniel's go: that part would restart.

## Solidus, and brackets also acceptable (Daniel, 29 Oct 2026)
"Explain why it is that way … it's okay also between brackets … explain why the one is in the syllabus while the other
is not." Every heading on the site keeps the solidus, Temperature / °C, because the 0610 syllabus (2026–2028, p. 55)
says "The solidus (/) is to be used" and Cambridge schemes print it (0610/52 and /62 June 2020: "temperature / °C and
time taken / s"). The why, said once on the IGCSE heading anatomy (Tables): the heading is a true equation, 40 °C ÷ °C
= 40, the number in the cell; the SI writes headings this way. Brackets, Temperature (°C), are ALSO ACCEPTABLE (common
in textbooks and US books; they show the unit but are only a label, not an equation). No 0610 scheme or examiner report
on disk gives or takes a mark for brackets. Said on: the IGCSE anatomy's `after`, both anatomies' Solidus note, the
build question's `why` (its chips unchanged), checklist `ts`. Never mark a bracketed heading wrong; the standard
shown stays the solidus, brackets the one contrast (memory few-choices-for-students).

## Raw data in the body: IA and EE (Daniel, 19 Oct 2026)
Is "raw data in the main body, or only a sample" an IB rule? Checked: no criterion says so.
- **IA:** the 2025 guide never mentions appendices. Data analysis is marked on how the data were "recorded, processed and
  presented" (p. 121), so the raw-data table goes in the body, then the processed-data table. A large data set (a data
  logger): a representative sample (one full run, a table or a graph) and one worked example of taking a value from it,
  then a table of the values from every run. That is the IB's advice in its subject reports (May 2019 onwards, compiled
  in a teachers' "Recommendations from IB" document), and the page says it is not a criterion.
- **EE:** examiners are not required to read appendices (EE guide p. 90): processed tables, one worked example of each
  calculation and a representative sample of the raw data in the body; the full raw data may go in an appendix.
- Homes: tables.js notes "What goes in the body of your IA / EE", checklist `tia` / `tee`, specimen IA "Raw data" job and
  the EE table tile, format's Compare table. Never call it an IB rule or say it earns a mark.

## Levels — ONE report, not three (Daniel, 24 Sep 2026)
Level colours: IGCSE green `--green`, IB IA blue `--blue`, IB EE burnt orange `--ee` (#B45309). EE was purple until
25 Sep 2026: at dot size it could not be told from blue. `--plum` is now only a data colour (SE bars in graphs).
There is **no level switch** in the top bar. A part's page shows its first level (IGCSE for most parts) and,
in the SAME list, the IB material marked **IB IA / IB EE** with a dashed outline and a light tint of its level colour (never an
empty box: Daniel, 25 Sep 2026), closed until clicked — so an
IGCSE student meets it and can open it out of curiosity. A build block whose `lv` excludes `g` becomes one of
these IB steps; red pens and question sets with their own IB version get a small IGCSE · IB IA · IB EE switch
inside their tab, and so does a tool (16 Oct 2026: a "Version" switch above any tool registered with `lv: 'gie'`,
`js/blocks.js` `B.widget`). Each part's page is **tabs** (Learn · Red pen · Mistakes to avoid · Test yourself · Keywords ·
Go further) and Learn is a **list of steps opened one at a time** — never one long scroll. Give every block a
short plain `title`: it becomes the step's name. The home page is the report itself, two pages of parts you
open in place (`WUL.reportMap` in `js/specimen.js`), each with "How the IB IA / IB EE changes this".
The notes below on `lv` still hold: they decide which steps are IB steps.

`g` IGCSE (Years 9–11) · `i` IB Internal Assessment · `e` IB Extended Essay. There is no top-bar switch. On a part
page every step, red pen and question set is drawn at its own level (`WUL.withLevel`), and `WUL.level()` returns that
level. Elsewhere `WUL.level()` is the reader's choice from the "I am writing" switch on Start from zero and the
Checklist, the Level switch on a tool page, or `?lv=`. Any content item may carry `lv:'gie'` / `'ie'` / `'g'` …
(absent = every level). `job`, `where`, `redpen`, `frames` may be per-level objects `{g:…, i:…, e:…}`; the reader
gets their level's value or the nearest lower one.

## A station
```js
WUL.station({
  id, stage: 'start'|'plan'|'record'|'show'|'sense'|'judge'|'finish', order: <n within stage>,
  title, levels: 'gie',
  job: 'One sentence, ≤ 25 words: what this part is for.',   // or {g,i,e}
  where: 'Where it goes in the report.',                       // or {g,i,e}
  ladder: { g:[…], i:[…], e:[…] },   // what each level ADDS; 1–4 short items each (markup)
  build: [ blocks… ],                // the teaching: 5–10 blocks, visual first
  redpen: { g:{…}, i:{…}, e:{…} },   // a weak example, marked up (see below); one per level where it differs
  traps: [ {bad, good, lv} ],        // 4–6 "where marks are lost": ✘ then ✔, each ≤ 20 words
  frames: [ '…___…' ] or {g,i,e},    // optional sentence frames (a block of type frames is usually better)
  test: [ questions… ],              // 7–10, mixed types; include IB-only ones (lv:'ie') where the station is gie
  words: [ {term, forms:[…], def, eg, lv} ],   // 3–8 keywords THIS station owns (see ownership list)
  further: [ {title, md, cite, lv} ],// 0–2 fenced "beyond the syllabus" panels, each with a real citation
  sources: [ 'IB Biology guide (2025) p. 121', … ]   // what the page was checked against
});
```

### Build blocks (`build: [...]`) — see `js/blocks.js`
- `{type:'anatomy', title, intro, model, parts:[{n,name,note}], after}` — a model answer with colour-coded parts
  `{1:…}`…`{6:…}` in the markup; the legend lights each part. **The best way to teach any written section.**
  `model` may also be `{table:spec}` whose cells use `{n:…}`.
- `{type:'steps', title, intro, stage:{table:spec}|{plot:spec}|{html}, steps:[{title, text, show:[els], focus:[els], hide:[els], lv}], always:[els]}`
  `show: ['e']` shows every `e-1`, `e-2`…; `hide` takes a picture away again, so `.panes > .pane` pictures can take
  turns in one place (on a phone only the current one takes room). A stage that calls `WUL.plot` at load must be
  lazy with a stub naming its data-els (`lazy()` in graphs.js and stats.js): tools/check.mjs does not load plot.js.
  Inside a stage, strip WUL.plot's own reveal ids (`still()` in stats.js) or the whole plot stays hidden.
- WUL.plot bars may be paired: `{at, off, w, dash, solid, el}`; `texts:[{x, y, t, tone, el, dy}]` writes on a plot.
  — a walkthrough that BUILDS a table or graph one step at a time. Every element with `data-el` starts hidden; each
  step reveals its `show` list (cumulative) and rings its `focus` list in yellow. It never moves on by itself.
  Table cells get an element id with `{t:'…', el:'iv-head'}`; the caption with `capEl:'title'`.
  Plot element ids are listed at the top of `js/plot.js` (`paper, axis-x, axis-y, ticks-x, ticks-y, label-x,
  label-y, title, caption, key, break, bars, bar-<i>, err-bars, pts-<id>, line-<id>, err-<id>`).
- `{type:'compare', title, bad, good, badLabel, goodLabel, why}` — ✘ and ✔ side by side. `bad`/`good` are markup,
  `{table:spec}`, `{plot:spec}` or `{html}`.
- `{type:'rules', title, items:['markup' | {t, lv, icon}]}` — the key things to remember.
- `{type:'callout', label, md}` — ONE sentence to remember.
- `{type:'note', tone:'ib'|'ee'|'igcse'|'warn'|'tip'|'house', label, title, md}` — use `house` for OUR rules
  (things that are good practice but not an exam requirement — say so honestly).
- `{type:'table', title, spec, after}` · `{type:'plot', title, spec, after}` · `{type:'grid2', title, intro, items:[{label, tone:'g'|'i'|'e'|'red', v, note}]}`
- `{type:'frames', title, items:['… ___ …']}` — sentence frames (`___` becomes a gap). Give every writing station some.
- `{type:'widget', title, name, opts}` — a tool (see below).
- `{type:'text', title, md}` — plain prose. **Use sparingly.** If it can be a picture, a table, a compare or an
  anatomy, it should be.

### Red pen
```js
{ title: 'A student wrote this. Five phrases would lose marks.',
  body: 'markup with [!a:the wrong phrase] …' | {table:spec with [!a:…] in cells} | {plot:spec},
  notes: { a:{label:'2–3 words, handwritten', why:'the reason, and what to write instead'}, … },
  fixed: same kinds, the corrected version (==highlight== what changed),
  fixedNote: 'one sentence' }
```
For a graph, `body:{plot:…}` and each note carries `el:'label-y'` (the plot element to ring), optionally `lx, ly`
(label position in viewBox units). 4–6 marks. Labels are short and blunt, like a teacher's pen: "units!",
"which amylase?", "n = 1", "human error?".

### Questions (`test`) — see `js/quiz.js`. Never free writing.
- `choose` `{q, opts:[{t, ok:true, why}, {t, why}…], show}` — exactly one right; EVERY option has a `why`. The options
  are shown in a fresh order (`keep: true` shows them as written), so their length, form or a stem word must never point
  to the right one: write the wrong ones as full and careful as it (`Biology Hub/docs/QUESTION-STANDARD.md` §3–4).
- `multi` `{q, opts:[{t, ok, why}…], why}` — tick all that apply.
- `sort` `{q, bins:[…], items:[{t, bin, why}…]}`
- `order` `{q, items:[in the right order…], why}` — drawn as numbered places with a card beside each; ▲ ▼ move the card, the numbers never move (21 Oct 2026)
- `spot` `{q, text:'… [!a:mistake] … [?:a fine phrase] …', why:{a:…}}` — include fine phrases too.
- `build` `{q, chips:[…], answer:[…] or answers:[[…],[…]], why}` — include 1–3 distractor chips.
- `show` (optional on any question): a table/plot/markup to look at.
Aim for 7–10 per station, at least four types, easy → harder, IB-only ones last with `lv:'ie'` (or `'e'`).

### Tools (widgets)
```js
WUL.widget('graph-doctor', function (host, opts, ctx) { /* build the DOM inside host */ });
WUL.tool({ name:'graph-doctor', title:'Graph doctor', blurb:'≤ 15 words', station:'graphs', lv:'gie', icon:'✚' });
```
A tool is placed in a station with `{type:'widget', name, opts}` and also gets its own page `#/tool/<name>`.
It must: work by tap and by keyboard (buttons, not bare divs); work at 360 px wide (no fixed widths wider than
the screen; SVG with viewBox and `width:100%`); never move on by itself (the reader presses a button); give
instant feedback that EXPLAINS; read `WUL.level()` when behaviour should differ by level; draw graphs with
`WUL.plot` so every graph on the site looks the same; use `WUL.data` numbers for the running example.
Helpers: `WUL.h(tag, attrs, kids)`, `WUL.md(markup, {inline:true})`, `WUL.table(spec)`, `WUL.plot(spec)`,
`WUL.plotScale(spec)` (→ `px(v)`, `py(v)` to place your own marks), `WUL.mean`, `WUL.sd` (=STDEV.S),
`WUL.fix(v, dp)`, `WUL.shuffle`, `WUL.store.get/set` (per-device memory, key prefix = your widget name),
`WUL.whenLive(node, fn)` (run fn once node is in the page — needed for getBBox).

### The markup (every content string)
`[[keyword]]` or `[[shown words|keyword]]` highlighted, tap for meaning · `==highlight==` ·
`__underline__` (the house style for emphasis — not bold) · `**bold**` sparingly · `*Species name*` ·
`{1:part}`…`{6:part}` anatomy colours · `[!k:mistake]` · `[?:fine phrase]` · blank line = new paragraph.
Units and symbols as real characters: cm³, dm³, s⁻¹, °C, ±, ×, −, µm, α, χ².

## Titles of tables and figures — ONE pattern, everywhere (Daniel, 25 Sep 2026)
"You must lead by example": every table and graph on the site that stands for part of a report carries a
full, informative title, in the SAME pattern, so students copy the pattern. Never "Raw data", "Results",
"Processed data (n = 5)" or "Potato cylinders in sucrose solution" on their own.

**Data tables** (title ABOVE the table):
`Table N. <kind of data> showing the effect of <independent variable (range, unit)> on <dependent variable, and what it was measured on>.`
- kind of data: IGCSE **Data** (one table holds the readings and the means, so there is no need to say which;
  Daniel, 25 Sep 2026) · IB **Raw data** (Table 1) · **Processed data** (Table 2: means, SD, rates) ·
  **Raw and processed data** · **Data and observations** (a table that holds readings and qualitative
  observations, e.g. `observations.js`). Items shown at every level use the IGCSE form.
- IGCSE titles stop after the dependent variable; IB titles end with n (and, for figures, the error bars).
- two measured variables: `… showing the relationship between <X> and <Y> in <organism/sample>.` Field data, where
  nothing was changed, use it too, with n as the number of transects: `Table 1. Raw data showing the relationship
  between distance from the low-tide mark (0.00–8.00 m) and the number of periwinkles per quadrat on a rocky shore
  (n = 5 transects).`
- add `(n = 5)` or a condition at the end when it helps: `… (n = 5 at each temperature)`.
- e.g. `Table 1. Raw data showing the effect of temperature (20.0–60.0 °C) on the time taken for fungal α-amylase to digest starch (n = 5).`

**Tables that plan the investigation** (variables, instruments, risks, weaknesses):
`Table N. <what the table lists> for the investigation of the effect of <IV> on <DV>.`

**Figures** (title BELOW the graph):
`Figure N. <type of graph> showing the effect of <IV (range, unit)> on <DV> (n = …; error bars = ± 1 SD).`
- type of graph: **Line graph** · **Bar chart** · **Scatter graph** · **Histogram** · **Box-and-whisker plot** ·
  **Dot plot** (means as crosses above categories, with error bars: used where a bar chart would need a cut axis).
- scatter / correlation: `Figure N. Scatter graph showing the relationship between <X> and <Y> (n = …).`
- histogram: `Figure N. Histogram showing the distribution of <variable> in <sample> (n = …).`
- IB: always say what the error bars are, inside the brackets.

**Rules that go with it**
- An explanation is never the title. "Soil is a category: separate bars" goes in a note or the `why`, and the
  graph keeps a proper figure title.
- In a ✘ example only the mistake being taught is wrong. A wrong-graph-type example still has a proper title;
  only a lesson ABOUT titles shows a bad title (and its fixed version shows the pattern).
- A teaching grid that is not part of a report (e.g. "where each job goes at each level") takes a plain
  heading, not "Table N.".
- `node tools/check.mjs` enforces this on every literal "Table N." / "Figure N." string outside a red-pen mark.

## Where axes start, and how the line is drawn (Daniel, 25 Sep 2026: "it needs to be very, very clear")
Biology rules, taught on the Graphs page (rules block, the `axis-start` widget, wrong examples, test items):
- **Bar chart / histogram:** the y-axis starts at 0. Always. (Cambridge's 9700 learner guide says "usually"; ours
  is stricter because a bar is read by its length: Correll et al. 2020, Yang et al. 2021.)
- **Line / scatter graph:** start at 0 if the points then fill more than half the grid; otherwise start at a round
  number below the lowest value and WRITE it at the corner. 0610 syllabus p. 56: "The axes do not have to include
  (0, 0)". An examiner report (0610 s21 Paper 51) accepts a clearly marked jump from 0, but we never draw one:
  **no zigzag anywhere on the site** except in a ✘ example (`axisBreak` is only for mistakes).
- **The line, IGCSE:** ruled, point to point, first point to last; a line of best fit only when the question asks
  (0610 w23 Paper 52 examiner report); never both kinds; no R² (not in the 0610 syllabus). **A line of best fit
  follows the points** (Daniel, 1 Dec 2026, after pupils ruled a straight line of best fit through a pulse-recovery
  curve in the Topic 9–10 test): straight only when the points lie along a straight line, otherwise one smooth curve
  drawn by hand in one clean, thin stroke (0610 syllabus p. 56: "a single, thin, smooth straight line or curve"; the
  schemes credit a smooth curve). So no IGCSE page says only "use a ruler" or "never freehand" without that exception,
  and the IGCSE pages show a curve of best fit (the graphs station's "When the question asks for a line of best fit").
  Its practice question (Daniel's "Yes, add one", 2 Dec 2026): "Draw a line of best fit" through pondweed points that
  rise steeply to a plateau (not pulse rate: no data from an assessed practical). The new question restarted the Graphs
  part's question-by-question detail (fingerprint 163q78g → xl1pg0; best scores and homework stay), and the part's old
  `keepV` went with it. The IGCSE word card no longer calls the potato osmosis graph a straight line: its points can
  bend at the high concentrations, and the Osmosis Lab Report is assessed. Its example is the amylase curve alone.
- **The line, IA/EE:** means with error bars, then ONE smooth curve or straight line of best fit through the trend
  when biology predicts the shape: the enzyme optimum (rise, then a steep fall) gets a smooth curve, potato osmosis a
  fitted straight line. Point to point only when no shape is expected. (Corrected 25 Sep 2026: Daniel caught
  "point to point, as for an enzyme optimum" — biology DOES predict that shape.) R² only for a line from a fitted
  equation (IB Tool 3; command term Draw); never for a hand-drawn curve. The optimum lies BETWEEN the tested
  temperatures. The EE guide says nothing about graphs. Never R² = 1.000 from a polynomial through every mean.
  IB model enzyme graphs on the site are `line: 'smooth'`; IGCSE ones are `'ruled'`. The conclusion walkthrough's
  green/red segments stay ruled on purpose (they mark the rise and the fall).

## Statistics live INSIDE the data analysis (Daniel, 25 Sep 2026)
Statistics keeps its own part (he likes it separate), but every place says the test goes inside the data analysis:
the Statistics tile ("no section of its own"), the Data analysis tiles (IA and EE), the IA analysis model (part 6,
"The statistical test"), the EE line of argument (a statistics step), a note "No separate statistics section", and
the Statistics page's "Where it goes" line.

## Parts that are not sections of their own say so (Daniel, 26 Sep 2026)
A part's `where` line (shown under its title as "Where it goes") starts "Not a section of its own:" and names the
section it sits in, whenever that is true at that level. The IA has four marked sections (Research design, Data
analysis, Conclusion, Evaluation), so at IB: background (the introduction, the question's context), variables,
apparatus and safety (the methodology) are inside Research design; tables, calculations, observations, graphs,
error bars and statistics are inside Data analysis; the measurement words are used inside the evaluation.
**Calculations go in the Data analysis, not the method** (Daniel asked; the guide's Data analysis criterion marks
data "recorded, processed and presented" and asks that "the method of processing can be understood easily"; his
own Unwritten Rules: "a worked example of each calculation between them"). At IGCSE, Variables, Apparatus, Risk
assessment and Method stay headings of their own. Say it once: no separate "Where it goes" block as well.

## Types of data pop-up (Daniel, 25 Sep 2026, after his Year 7 poster "Types of data")
A keyword can carry `fig: 'data', hi: 'continuous'|'discrete'|'quant'|'qual'|'nominal'|'ordinal'`: its pop-up then
opens wide with `WUL.figs.data` (quantitative = continuous / discrete; qualitative = nominal / ordinal; which test
each leads to; "counting does not always mean χ²"; the IB's D3.2.14 use of "discrete" for blood group). Used by
`measured variable`, `discrete variable` (stats) and `continuous variable`, `categorical variable` (graphs), and
linked from the "Choose the right test" table. Pop-ups close on a WIDTH change only (a phone's toolbar changes height).

## "Two-tailed" is explained where it is used (Daniel, 25 Sep 2026)
The worked t-test has a step "Two tails: either direction" before "Find p"; a grid "Two tails or one?" follows it
(WUL.tailsSvg: t distribution, df = 8, critical t 2.31 two-tailed / 1.86 one-tailed, checked in R). The keyword
`two-tailed test` (fig: 'tails') links every mention: How to report a test, the red pen, the IA and EE models,
Find your test. The two-tailed test IS the normal t-test (=T.TEST(…, 2, …); R's default); one-tailed only when the
direction was predicted before collecting data.
Then "Significant or not? Where t lands": the same curve twice, t = 1.15 in the white (50 °C times 66, 76, 66, 76,
66 s: mean 70 v 74 s, p = 0.28, not significant) and t = 5.77 beyond the red (p = 0.0004). What the red tails
are is the pair's own `intro` line, not a separate step (Daniel, 25 Sep 2026): with NO real difference, chance
alone puts t in the red 5 % of the time, so t in the red means p < 0.05.
Wording of p, always: "if there were no real difference, a difference this large would happen by chance less
than 5 % of the time" — NEVER "a less than 5 % chance that the difference is due to chance".

## The p-value has ONE home (Daniel, 25 Sep 2026: "use fewer words; link, don't repeat")
`stats.js` block `id: 'pvalue'`, "What the p-value means", placed BEFORE the worked t-test: one question ("if there
were no real difference, how often would chance alone give a result like yours?"), p read as "times in 100", below /
above 0.05, the memory line "Too rare for chance? Stop pretending." (Daniel chose it; rejected: "…the null will fly", and "Small p, big news" because a non-significant result can be big news), NO second example (a coin was tried twice and confused
Daniel: the enzyme example is enough), and "never the chance that your hypothesis is right". Everywhere else: one short line and a link to
`#/part/stats/build/pvalue` (app.js opens that step: `#/part/<id>/build/<block id>`). Never write "unlikely to be
due to chance": write "statistically significant" or "chance alone would rarely give a difference this large".

## Chi-squared has TWO worked examples (Daniel, 25 Sep 2026)
1. A choice (goodness of fit): woodlice, 32 damp v 8 dry against 20 : 20, χ² = 14.4 (Table 2).
2. Two species (association), the ecology test students meet first (C4.1.15): the Course Companion's heather and
   moss (*Rhytidiadelphus squarrosus*), Caer Caradoc, 100 random quadrats, 57 / 7 / 9 / 27; E = row × column ÷
   grand total = 42.2 / 21.8 / 23.8 / 12.2; χ² = 42.4 with E rounded, as the book and Daniel's C4.1 deck do (42.1
   unrounded, as R's `chisq.test(…, correct = FALSE)` in Learn R); df = 1; 3.84; positive association; not a cause
   (shade and damp under heather, trampled paths). A stepper, Table 3. Find your test's association answer uses the
   same numbers. Beside the table, Figure 2: O (solid) and E (dashed) bars for the four groups with O − E = ±14.8
   (Daniel's C4.1 slide 58); each bar shares its data-el with its table cell, so a step lights both.

## Check your data before a t-test (Daniel, 25 Sep 2026: "they really need to test for normality and homoscedasticity")
Stepper `id: 'checks'`, "Beyond the IB guide", right after Find your test (whose t-test answer links to it). Drawn as
his C4.1 slides 52–55, imagined heather heights: one bell (66 quadrats, 5 cm classes) → each group on its own (with
moss mean 41.5, without 25.8, SD about 4; mixed = two peaks, which only shows the groups differ) → where each check goes
(guide 8's doctor: a child's height against children of the same age; never all the raw data in one pile) → pairs and
lines (the differences of a paired t-test; the residuals of a line) → a similar spread, needed by Student's t-test,
ANOVA and Pearson's r but NOT by Welch's t-test (SD 4 v 4, and 2.5 v 8; warning sign: the largest SD more than twice
the smallest; the word homoscedasticity) → the tests (Shapiro–Wilk on each group; Levene's test, `leveneTest()` from
R's car package; H₀ = the condition holds, so p ≥ 0.05 is no evidence of a problem, not proof; with 5 values nothing
can show much: say normality was assumed) → if one fails (a rank test: Mann–Whitney U, at least 4 + 4 or 3 + 5).
χ² needs neither, only every E ≥ 5. Keywords: normal distribution, homoscedasticity. Until 27 Nov 2026 the spread was
tested first (an F-test) and Welch's t-test was the way out when it failed; since guide 8 Welch's is the default, so
the spread is never tested before a two-group t-test (see *Which test? follows guide 8*).

## Many tests need a correction (Daniel, 25 Sep 2026)
Wherever the lab warns against t-tests between every pair (red pen, Mistakes to avoid, Find your test), it also
names the way out: a [[correction for multiple comparisons]]. Where it gives the risk, it is guide 8's: more than 25 %
for 10 pairs (see *Which test? follows guide 8*). Bonferroni, the simplest: 0.05 ÷ number of tests
(10 pairs of five temperatures: each p below 0.005). Learn R's shelf shows `pairwise.t.test(…, "bonferroni")`,
which multiplies each p instead, so it is still compared with 0.05.

## Which test? follows guide 8 (Daniel, 27 Nov 2026)
Daniel's guide 8, *Which statistical test?* (`NLCS/Lab reports-IA-EE/8) Statistics Decision Tree - Biology IB.pdf`; every
word is in `Sources/8) Statistics Decision Tree/build_tree.py`), and the Write-Up Lab say the same. The test chooser
(`js/widgets/test-chooser.js`) follows its route: describe first (mean and SD, or median and IQR; the range under 5
values; independent values only; 1–2 values: no test) → counts, a difference or a relationship → the test, its check,
where that check goes, and the rank test if it fails. The rules:
- **Two groups of different individuals: Welch's t-test**, with no test of the spread first (`=T.TEST(…, 2, 3)`; R's
  `t.test()` default). Student's t-test needs a similar spread; Welch's does not. Paired values: the paired t-test;
  one group against a fixed value: the one-sample t-test.
- **Each normality check goes where the test looks:** each group on its own; the differences of a paired t-test; the
  residuals of a line (Pearson's r); never all the raw data in one pile.
- **Three or more groups:** ANOVA (or Kruskal–Wallis) first; Tukey's (or Dunn's) only if p < 0.05. Never a t-test for
  every pair: with 5 groups (10 pairs) the risk of at least one false "significant" result is **more than 25 %**
  (simulated in R: 27 % with n = 5, 28 % with n = 10), never "about 40 %" (1 − 0.95¹⁰ is true only for independent
  tests). Inside the IB guide: two groups chosen before the data are collected, or a correction.
- **A relationship:** every raw value, never the means. A straight line → Pearson's r and R² (residuals: a bell, an
  even spread), else Spearman's rank; a curve that only rises or only falls → Spearman's rank; a rise, then a fall →
  no correlation test: compare the groups. So the potato figure (six means) gives R² for its trend line only; the
  site's r is the moss and light quadrats' r = −0.86 (n = 20).
- **Labels as Tool 3 has them:** the t-test (Welch's, paired, one-sample), χ², r and R² carry "IB · Tool 3" (the blue IB
  tag); Mann–Whitney U, Wilcoxon signed-rank, Spearman's rank, ANOVA, Kruskal–Wallis, Tukey's, Dunn's, repeated
  measures, Friedman and Fisher's exact test carry "Beyond the IB guide" in the extension violet (`--ext`).
- **The smallest n for a rank test to reach p < 0.05:** Mann–Whitney 4 per group (or 3 and 5), Wilcoxon signed-rank 6,
  Spearman 5 (exact, checked in R).
- **Error bars as guide 3:** range (fewer than 5 values), SD, SE, IQR; confidence intervals only as extension.
- The worked t-test (40 v 50 °C) is a Welch's t-test: with equal n and equal SD, Welch's and Student's give the same
  t = 5.77, df = 8, p = 0.0004 (R), so every report line on the site keeps its numbers. Every number on the chooser's
  cards is listed, with its data, at the top of `test-chooser.js`.

## Overlapping error bars never decide (Daniel, 25 Sep 2026: "fix this, but make sure you explain")
- No overlap (SD, five or more repeats): "a real difference is likely; a test can confirm it".
- Overlap: "the graph **alone** cannot show a difference" + the test's p-value. NEVER "these data do not show a
  difference", "cannot be separated" as a rule, or "no significant difference" from overlap alone.
- The proof on the page (errorbars.js): soils A and D with n = 10 → p = 0.06; the SAME means and SD bars with
  n = 30 → t = 3.47, df = 57.7, p = 0.001 (Figure 6; Welch's t-test, as guide 8; checked in R, 27 Nov 2026). SD bars show the plants, the test weighs the means.
- Per kind of bar (Cumming, Fidler & Vaux 2007, "Go further"): SD overlap depends on n; SE bars (n ≈ 10+) that
  overlap → p > 0.05, a one-SE gap → p ≈ 0.05; 95 % CIs that do not overlap → p < 0.05, overlap of up to half an
  arm → p ≈ 0.05. Daniel's own IB R tutorial had overlapping CIs (79.4–84.0 vs 75.0–79.8) with t-test p = 0.010.

## The running examples — `js/data/datasets.js` (use these numbers; never invent other amylase data)
- `WUL.data.amylase` — amylase + starch; iodine sampled every **10 s**, so times are multiples of 10 s and their
  uncertainty is **± 10 s** (the sampling interval, NOT the stopwatch's 0.01 s). IGCSE: 3 trials, means
  180/117/73/53/93 s at 20–60 °C. IB: 5 trials, fungal α-amylase from *Aspergillus oryzae*; means
  178/118/74/54/98 s, SD 8/8/5/5/8 s, SE 4/4/2/2/4 s (whole seconds like the means; 8.37/5.48 and 3.74/2.45 before rounding), rate (1 ÷ mean time) 5.6/8.5/13.5/18.5/10.2
  ×10⁻³ s⁻¹. Optimum near 50 °C. Temperature ± 0.5 °C.
- `WUL.data.soils` — bean seedlings, 4 soils A–D, n = 10: means 43.0, 43.6, 44.0, 44.3 cm; SD 1.4, 1.6, 1.3, 1.5.
  A to D differ by 1.3 cm (3 %); the SD bars overlap. The bar-chart / truncated-axis example.
- `WUL.data.shore` — a PRACTICE rocky shore (16 Oct 2026): five transects (n = 5), a 0.25 m² quadrat every 2.00 m
  from the low-tide mark (± 0.01 m); periwinkles counted (whole numbers, no ±) and rock-surface temperature (probe,
  ± 0.1 °C). Count means 2.4/7.0/13.8/10.8/3.0, SD 1.1/1.6/2.4/3.4/5.6, medians 2/7/14/10/1; temperature means
  18.1/19.2/20.4/21.9/23.4 °C, SD 0.2/0.3/0.3/0.4/0.4. At 8.00 m the counts (0, 1, 13, 0, 1) are skewed. Made
  up for teaching; never replace it with a class's own field data.
- Other examples are fine (pondweed and light, potato cylinders and sucrose, catalase and hydrogen peroxide,
  yeast and sugars, woodlice and humidity with a choice chamber) — biologically correct, realistic numbers.

## Text fills its box (Daniel, 25 Sep 2026: "make sure they expand the whole width available")
No `max-width` in `ch` on text inside a box or a page column (step text, intros, afters, the part's job line, the
home lede). A short measure left white space beside the words and he read it as broken. Only the big home heading
keeps its 17ch, for its shape.

## Header and footer (Daniel, 26 Sep 2026)
The header carries "← Biology Hub" (https://nlcsbiology.com/biology-hub/, same tab) at the TOP LEFT, above the name,
in the Bio English Lab's style (12.5 px, muted): the same place on every site that sits straight under the hub.
It goes ONE level up (Daniel, 26 Sep 2026): only the home page says "← Biology Hub"; a tool says "← Tools"; every
other page says "← Write-Up Lab" (app.js route() sets it). The footer never repeats "Made by":
the name is in the header once. It says "Something wrong, or a suggestion? Please contact me:" + the work address,
then what the site is checked against, then the licences.

## Writing rules (Daniel checks every word)
0. **The reader IS the student** (Daniel, 24 Sep 2026). Speak to them as "you". Never write about "a student",
   "students" or "the learner" as if a teacher were reading. Simple words, plain headings, no clever or showy
   introductions. Third persons only for someone else: another student's example, people in an experiment,
   the examiner, members of your group.
1. **Short.** A sentence carries one idea. Most sentences under 20 words. No paragraph over 3 sentences. If a
   block needs more than ~60 words of prose, turn it into a visual, a list, a compare or an anatomy.
2. **The examined word, not the everyday one.** No phrasal verbs (take in, carry out → "was carried out" is the
   one standard exception in methods, used sparingly; go up → increase; find out → determine). "Amount" is never
   a property: volume, mass, concentration, number. Name the process precisely.
3. **Second person, present tense** for teaching text ("You name the…"). **Model answers are impersonal:** third
   person, past tense, passive, never I / we / my / our / you (the checker rejects them). The models use the past tense, the
   best choice; a pupil's method in the present passive is accepted (see *Past or present tense* below).
4. **British spelling**, no exclamation marks, no filler, no emoji. Underline (`__`) for emphasis, not bold.
5. **Keywords:** highlight a keyword the first time it appears in each block. Every `[[keyword]]` must be defined
   by some station (checker enforces). Define only the keywords your station owns (list below); reference the
   rest freely. Definitions: one sentence, ≤ 20 words, at the depth an IGCSE student can use; an `eg` from biology.
6. **Honest about sources.** Distinguish an exam requirement from good practice (`note` tone `house` = "Our
   rule"). Never claim something earns or loses a mark unless RESEARCH-cambridge.md or RESEARCH-ib.md says so.
   Quote the IB criteria only as written there. Never invent a citation: every `cite` must be a real, findable
   source (author, title, year); if unsure, leave `further` out.
7. **Biology must be right.** Enzymes: active site, substrate, enzyme–substrate complex, denaturation (tertiary
   structure, hydrogen/ionic bonds). Do not simplify into something false. Fence university-level material in
   `further`.
8. **Visual first.** Tables and graphs must be SHOWN (WUL.table / WUL.plot), not described. Examples short.
   Highlight the parts that matter with `==…==` or anatomy colours.
9. **Corrections to respect** (from BRIEF.md): a ±2 °C fluctuation is RANDOM error (an offset is systematic);
   control measure = what reduces the risk, emergency action = what to do if it happens; at IB the conclusion
   answers the RQ with processed data, then (if one was stated) a sentence on whether the data support the hypothesis
   ("evaluate hypotheses" is an IB skill; the TSM checks it, p. 79),
   never "first" or "earns nothing alone": the guide says neither (Daniel, 3 Oct 2026);
   IB Evaluation 5–6 = RELATIVE impact (rank the weaknesses); extensions are not in the 2025 IA criteria;
   Cambridge: > half the grid (not ¾), crosses or encircled dots (large dots penalised), axes need not start at 0,
   titles are good practice but never a 0610 mark, a key IS a mark; best-fit lines are allowed at IB (Tool 3) when
   the shape is justified, extended beyond the data only as a dashed line said to be extrapolated (Tool 3,
   p. 31; 1 Nov 2026); R² only for a fitted trend line; no confidence intervals (not in
   the IB course); Campbell 12th ed. = Urry et al.; the new EE: 30 marks, criterion E = Reflection on the RPF.

## Past or present tense (Daniel, 26 Oct 2026)

A colleague pointed out that IAs and EEs accept the present passive, and the IB sets no tense: it marks whether a method
can be repeated. Published papers usually write the method in the past tense, because it records what was done. So the
lab teaches: **the passive voice, usually the past tense; the present passive ("the tube is heated") is also right; one
tense in every step.** The models stay in the past
tense. The Test System's method tick (v4.128) reads the same way; the reflection's lab-report rubric too.

**The past passive is the best choice (Daniel, 4 Nov 2026).** After the same colleague's point, Daniel asked what
scientific writing accepts: "yes, both are accepted, but the best one is" the past. Writing guides agree that a method is
in the past tense, because it reports finished work; the present passive reads as a protocol. The same evening: pupils
are told why, in plain words: most scientists write a method this way, in research articles and in master's and PhD
theses, so "it's better to start practising it now" (the method rules: "Best: … Practise it now.", then "Also
accepted: …"; the Lab Report Guide's Method section says the same). So the lab now says:
**best, the past passive; accepted, the present passive and numbered instructions; one form and one tense in every
step.** Three more points from the same research: the present tense is right for what is still true ("Table 2 shows the
means", report rules); a step never begins with a purpose before a passive verb ("To calculate the rate, the time was
recorded" says that the time calculated it), so the reason goes at the end (method rules); and the school convention
stays third person and passive, although *Nature* prefers the active voice (the report station's Go further). Changed:
the method station (ladder, compare, rules, a test option's why), the report station (ladder, anatomy, rules, two test
options' whys, `scientific voice`, Go further), the checklist (voice, steps) and the specimen's Method job. No question
or option changed: every fingerprint and `data/parts.json` are the same. The reflection's 📋 Lab Reports guidance and
report prompt say the same (§40.226). The Test System's marking is unchanged: a method in the present passive or as
instructions keeps its tick, and the past passive may be named once as a next step (v4.128).

## Instructions are right too (Daniel, 28 Oct 2026)

Since 4 Nov 2026 the lab calls them accepted, and the past passive the best choice (*Past or present tense*).


Of a pupil's method written as numbered instructions: "this is a very good methodology, and set as instructions is also
used in science, no?", then "yes, accept instructions in the Write-Up Lab too". A method may be numbered instructions
("Measure 5.0 cm³ …", "Heat the solution to 40 °C"), the form of protocols and planning answers, as rightly as the
passive; one form in every step, judged as a whole (a slip or two is a next step, never the reason a method is wrong).
Never "I" or "we". The models stay in the past passive. Where the lab said otherwise: the method station's ladder,
its compare card (now "Too vague to repeat, or exact": vague and exact instructions side by side, so only exactness
differs), "Rules for a method", the red pen tf-c's why, the report station's rules, the checklist (voice, steps) and
the specimen's Method job. Two test questions marked an instruction wrong; in each, that wrong option became a
first-person one ("I measured …", "Next, we added …") and the right one's why says the instruction is right too, so
both parts keep their records (`keepV`; data/parts.json byte-identical). The Test System's heart-rate prompt reads the
same (§method-form, §method-whole).

## Keyword ownership (define only yours; `[[…]]` any)
- variables: independent variable, dependent variable, control variable, fair test, interval, monitored variable
- report: lab report, passive voice, third person, scientific voice
- question: research question, aim, system (as "the system": the organism/tissue/enzyme studied)
- background: scientific context, literature review, background theory
- hypothesis: hypothesis, prediction, sketch graph, optimum
- apparatus: apparatus, materials, resolution, uncertainty, measuring instrument
- safety: hazard, risk, control measure, emergency action, ethics, environmental impact
- method: method, equilibration, pilot run
- tables: raw data, processed data, solidus, column heading, decimal places
- processing: mean, rate, percentage change, significant figures, worked example, derived quantity
- observations: qualitative data, quantitative data, observation
- graphs: line graph, bar chart, histogram, scatter graph, line of best fit, extrapolate, interpolate, key,
  continuous variable, categorical variable, axis, scale
- errorbars: error bar, standard deviation, standard error, range (of data), interquartile range, spread
- stats: t-test, chi-squared test, null hypothesis, p-value, correction for multiple comparisons, normal distribution,
  homoscedasticity, correlation coefficient, coefficient of determination,
  statistically significant, correlation, causation
- analysis: trend, anomalous result, gradient, plateau
- conclusion: conclusion, published value, justify
- discussion: discussion, discrepancy, synthesis
- evaluation: evaluation, weakness, limitation, improvement, relative impact, extension
- measurement: accuracy, precision, reliability, validity, random error, systematic error, repeatable,
  reproducible, true value, technical replicate, true replicate, pseudoreplication, calibration, zero error
- sources: citation, in-text citation, reference list, bibliography, Works Cited, MLA, DOI, access date
- format: word count, appendix, candidate code, title page
- integrity: academic integrity, plagiarism, collusion, collaboration, malpractice, paraphrase
- reflection: Reflection and Progress Form, viva voce, reflective statement, Researcher's reflection space

## Check your work — required before you commit
1. `node tools/check.mjs` (from `labs/write-up-lab/`) must print `✔ all checks passed`. A warning about a station
   you did not change still deserves a look; an error in yours must be fixed. It recomputes the amylase means and SDs
   and, since 16 Oct 2026, the practice shore's means, SDs and medians.
2. Start a static server yourself, from the Biology Hub folder:
   `python3 -m http.server 8830 --bind 127.0.0.1` (smoke.mjs expects :8830). `?lv=g|i|e` before the `#` sets the
   level used by Start from zero, the Checklist and the tool pages; part pages ignore it (each step is drawn at
   its own level).
   - `node tools/smoke.mjs <station-id> [more ids]` renders each station in headless Chrome, with every Learn step
     open, and reports script errors, missing tools and empty sections. It loads each part with `?lv=g`, `i` and
     `e`, but a part page ignores `?lv`, so the three loads are the same page: the red pen and Test yourself are
     checked at their first level only. It must pass. Since 16 Oct 2026 it also fails a part whose per-level `where`
     shows one line, or that hides an IB rule (see "IGCSE advice never reads as the IB's").
   - Then LOOK at your pages: headless Chrome `--screenshot --window-size=W,H` (or the Browser pane opened with
     navigate) at 1440 × 4000 and at 390 × 6000, and read the PNGs. Save screenshots in your own scratchpad,
     never in the site. Fix what looks wrong: clipped text, overflow at 390 px, crossed label lines, a graph that
     is not to scale, a legend that covers data. Tools that need tapping: drive them in the Browser pane and
     confirm each button does what it says.
3. If you touched the page code, signing in, saving or homework: `node tools/account.mjs` (same server) must pass.
4. Read your own text once more against the Writing rules.
