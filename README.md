# Write-Up Lab

**Learn to write up an experiment, one part at a time** — from a Cambridge IGCSE Biology lab report to the
IB Internal Assessment and the IB Extended Essay.

Made by **Dr Daniel Mompel Riera**.

![The Write-Up Lab's front page: learn to write a lab report one part at a time, and the parts of a report laid out on two pages](assets/readme.png)

## What a student can do

- **Explore a complete report.** The front page is one IGCSE lab report (amylase and temperature), laid out as
  two pages of parts. Click a part and it opens in place: the IGCSE example, what it does, where marks are lost,
  and buttons that show how the IB Internal Assessment and the Extended Essay change it. Parts that exist
  only at IB sit on the same pages with a dashed outline.
- **Learn each part.** Every part has its own page in tabs: Learn (short steps you open one at a time,
  with the IB steps marked, and advice that holds only at IGCSE marked IGCSE) · Red pen on a weak example ·
  Mistakes to avoid · Test yourself · Keywords. The top of each part says what it is for and where it goes at
  each level, and a "Compare" bar shows how the part changes from IGCSE to the IA and the EE.
- **Practise on tools**: build a table, choose the right kind of graph, plot points on graph paper, find the
  faults in a graph, see error bars change as the data change, choose a statistical test (as the IB's guidance asks: H₀ and H₁ just before each test, Welch's t-test for two groups), share out an IA or EE
  word count, and build a research question, a risk assessment and a reference. Inside a part, a tool with an
  IB version has a switch between its IGCSE and IB versions.
- **Start from zero** — a route through the parts in order, for a student who has forgotten everything.
- **Check my report** — the checklist for their level, ticked against their own report.

- **Homework** — a teacher can set whole parts as homework from the labs' teacher page. A part is finished when
  every red pen in it is done (each version: IGCSE, IB IA, IB EE) and every question is answered, the IB ones too.
  The homework page and each part show what is left.

Progress and ticks stay on the student's device. A student who signs in with their school Google account also
has their work saved for their teacher: the red-pen mistakes found, the questions answered (and which were right
first time), the Learn steps, Mistakes to avoid and Go further opened. Keyword cards and time are never recorded.
The checklist ticks stay on the device.

## Checked against

The IB Biology guide (first assessment 2025), the IB Extended Essay guide (first assessment 2027), the IB
Sciences experimentation guidelines (2023) and the Cambridge IGCSE Biology 0610 syllabus (2026–2028) with its
mark schemes and examiner reports. Where something is good practice rather than an exam requirement, the page
says so.

<details>
<summary><b>Behind the scenes</b></summary>

The `tools/` named here stay on Daniel's computer: they are not in this repository (since 18 Oct 2026).

- Static files, no build step to run the site. Open `index.html` through any web server.
- The content of each part is one file in `js/stations/`; each tool is one file in `js/widgets/`.
  `SPEC.md` is the rule book for writing either.
- `node tools/check.mjs` checks every part before anything is published: every question has a right answer,
  every highlighted keyword has a meaning, every red-pen mark has an explanation, model answers are written
  impersonally, and the example data are recomputed. `node tools/check.mjs --stamp` also refreshes the
  version stamps.
- `node tools/smoke.mjs` opens every part in a headless browser, with every Learn step open, and reports any
  error (the red pen and Test yourself are checked at their first level). It also fails a part that hides an
  IB rule, or that shows only the IGCSE line of "Where it goes".
- `node tools/account.mjs` checks signing in, saving and homework in a headless browser, against a fake Google
  sign-in and a fake teacher's script: nothing real is signed in to or written.
- `node tools/check.mjs --stamp` also writes `data/parts.json`, the list of parts (and what finishing each takes)
  that the teacher's spreadsheet scores homework against, and copies the shared sign-in (`labs-shared/signin.js`).
  Saving goes to the labs' Apps Script, the same one as the Biology Hub's labs and Bio English Lab (`js/config.js`).
- The answers to the self-tests are in the page. This site teaches; it does not grade.

</details>

## Licence

Code: AGPL-3.0 (`LICENSE`). Teaching material: CC BY-NC-SA 4.0 (`LICENSE-CONTENT`). See `NOTICE`.
