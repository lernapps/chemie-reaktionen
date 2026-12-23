---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "Chemie – Chemische Reaktionen" (de, en), strand `chemie/chemische-reaktion`. Plan: the highest in
`.vibe/plans/`. Notes for authors (Tafel, experiments): `.vibe/notes/tafel.md`. The rules of the epic bind:
`git show FETCH_HEAD:konzepte/epic/regeln.md` after `git fetch origin vorgaben`.

**Never name a school grade** in any text, title, README or description.

## Curriculum

- Schulform, Land, Jahrgang: none named in the app.
- Orientation: KMK, Bildungsstandards im Fach Chemie für den Mittleren Schulabschluss (Jahrgangsstufe 10), Beschluss
  vom 16.12.2004, https://www.kmk.org/fileadmin/Dateien/veroeffentlichungen_beschluesse/2004/2004_12_16-Bildungsstandards-Chemie.pdf.
  Used: F 3.1, F 3.4. Order and depth are derived by us, not quoted from a Lehrplan.
- Die App gehört zum Strang `chemie/chemische-reaktion` der Lernlandkarte (`strand` in `src/app.yaml`, Format 2). Jede
  Übungsseite nennt in `competencies` die Bausteine, die sie übt: ids aus `map/chemie.yaml` in lernapps/apps, nur aus
  diesem Strang. Fehlt ein Baustein, wird er dem Katalog vorgeschlagen, nicht in der App erfunden.
- Die App entstand aus der Seite `reaktionen` der App anorganische-chemie (Entscheidung KD-20: eine App, ein Strang).
  Seiten-ids und Adressen (`reaktionen/<seite>/`) sind von dort übernommen.

## Competencies

Je Seite ein Baustein, Datei `src/<kapitel>/<seite>.yaml`. Pages, files and state: plan 03.

- `reaktionen` (Neue Stoffe entstehen): kennzeichen-chemischer-reaktionen (`reaktionen`),
  reaktion-oder-zustandsaenderung (`zustandsaenderung`), wortgleichung, massenerhaltung,
  reaktionsgleichung-aufstellen (`reaktionsgleichungen`, moves to the app of lernapps/apps#421 later).
- `verbinden-zerlegen`: recap elemente-und-verbindungen (`vorwissen-elemente`), synthese-und-analyse, verbrennung.
- `umkehren-beschleunigen`: umkehrbarkeit-chemischer-reaktionen, temperatur-und-reaktionsgeschwindigkeit.
- `vorwissen`: recaps stoffeigenschaften, aggregatzustaende, teilchenmodell, formeln.
- Existing exercise and page ids never change. A page's exercises go into the chapter's `selfAssessment`
  (skill `lernapps-explainer-self-assessment`).

## Principles of the subject

- Observe before explaining: each chapter starts with an experiment (section `versuch`); the sentences name only what
  one sees, the explanation follows. Open spot for the lab component: `.vibe/notes/tafel.md`.
- Three levels: each picture or table says "Stoff", "Teilchen" or "Formel"; the text never changes level silently
  ("copper is red" is about the substance, not the atom).
- Models grow: a new model starts with a finding the old one does not explain.
- Misconceptions are the distractors: particles grow when heated, air between them, matter vanishes when burning, salt
  vanishes when dissolving, breaking bonds releases energy.
- Outside this explainer: formulas (except the old equation page), oxidation/reduction, energy of reactions.
- Never heat a stoppered vessel in an experiment. Replaced question content gets a new exercise id.
- Every `true-false`, `matching`, `ordering` and `number` exercise has a `hint`. `ordering` items are short (2–3 words,
  soft hyphens in long words), else words break at 360 px. Table cells with two substances: second line starts with "+".
- Each chapter starts with simple but non-trivial exercises and ends with harder ones (several steps, new substances
  or situations, reasoning); exercises test exactly the learning goal (rules, addendum 3).
- No trivial exercises; feedback names the error and the way, never the result. No numbers in `ordering` options.
- Dangerous experiments: no amounts, no instructions.

## Openings (rules, addendum 4; `konzepte/epic/einstieg.md` on `vorgaben`)

- Pick the learner up before the topic: world, role, thing, question; introduce a word before using it.
- World and role of this app: you are in a lab and write your experiments into your lab notebook (your "Laborbuch"); a
  teacher shows the experiments. Every opening is understandable on its own.
- Sentences: one thought each, about 15 words at most; a new word gets its own sentence, no insertions between commas.
  "Stell dir vor" only once, on the first learning page (`reaktionen`). The app intro is no table of contents.
- First learning page: all four steps, 3 to 5 short sentences. Other pages: only what links to the known, in a few short
  sentences. Recap pages: no world, no role.
- Learning goal after the world. No opening reveals the result of a guess. Danger notes stay at the experiment.

## Spelling

Iod, Oxid, Cobalt, Bismut, Calcium; Kochsalz (Natriumchlorid) once, then one name; alkalisch (solution), Base
(particle); Oxonium-Ion H₃O⁺, Hydroxid-Ion OH⁻; Ausgangsstoffe, Produkte (Edukte only as glossary word);
Schmelztemperatur, Siedetemperatur; "Wasser" for the substance, "Wasser-Molekül" for the particle.

## Content structure

- Chapter folder `src/<chapter>/` with `chapter.yaml` (title, summary, pages), listed in `src/app.yaml`: `vorwissen`,
  `reaktionen`, `verbinden-zerlegen`, `umkehren-beschleunigen` (the last two come with plan 03).
- Übungsseiten: the sections in this order and with these ids: `warum`, `regel`, `beispiel` (a box `example`), `uebung`.
  The first practice page of a chapter has a section `versuch` before `warum`. Titles: Warum, Regel, Beispiel, Übung (English: Why, Rule, Example, Practice). Every page has at least one exercise in
  `uebung`.
- Wiederholungsseiten: `recap: chemie/<id>` instead of `competencies`, only descriptive blocks (`regel`, `beispiel`)
  and one `self-test` at the end, no exercise, one competency each, with `recapTitles` (title from the learning map); title "… – kurz wiederholt". The content comes from the page of the app
  anorganische-chemie that teaches the competency; correct it there as well.
- A page explains one competency group in about 150–250 words in plain German plus exercises.
- Ids short and stable; never reuse a removed id (`explainer-stable-ids`).

## Languages

- `languages: [de, en]`, German first. Every learner text is a map `{ de, en }`; ids, numbers, formulas, symbols are the
  same.
- English terms: Reaktionsgleichung = reaction equation, Koeffizient = coefficient, Zustandsänderung = change of
  state, Ausgangsstoff = starting substance, Produkt = product.

## Terminology

- Learners are addressed with "du". Short sentences, active voice, technical terms explained at first use and as a
  `definition` block (glossary).
- Terms: chemische Reaktion, Zustandsänderung, Reaktionsgleichung, Koeffizient, Index, Ausgangsstoff, Produkt, Atom,
  Formel.
- Avoid "Ion", "Bindung", "Elektronegativität", "Stoffmenge" (other strands, not taught here).
- Chemistry notation in `formula` blocks and in text with `\ce{…}`; in questions of quiz type plain Unicode (see below).

## Exercise patterns

- Auswählen: `multiple-choice` where several options are right, every option with `info` (`vorgang-art`).
- Urteilen: `true-false` with the reason in `explanation` (`atome-entstehen`).
- Ausgleichen: a `number` question with the equation and a blank `x` in its text (`x H₂ + O₂ → 2H₂O`, plain Unicode),
  the typical mistake per exercise with its message. The equations are fixed in the YAML; every equation was checked
  against a Wikipedia article (water, magnesium oxide, ammonia, methane).
- Ordnen: `ordering` for a fixed order (`gleichung-schritte`).
- Self-assessment: one per chapter with practice pages. The chapter `vorwissen` has
  none: recap pages have no exercise. New exercises: add 1 to 3 of them to `selfAssessment`, as skill
  `lernapps-explainer-self-assessment` says.

## Figures

- Own SVG or pictograms in `src/images/` (public domain); `alt`, caption with the level, look at 360 px. No own
  component for what C-01/C-02 will show.

## Sources

- KMK Bildungsstandards (above).
- Serlo Chemie (CC BY-SA 4.0), linked only, no sentences copied: `https://de.serlo.org/chemie/18885/chemische-reaktionen`,
  `https://de.serlo.org/chemie/155738/chemische-zeichensprache`.
- Reaktionsgleichung (de.wikipedia.org, CC BY-SA): facts taken, no sentences copied; exercises link to the article.

## Adding a chapter or round

1. Write the competency ("Ich kann …") with its id from `map/chemie.yaml` (strand `chemische-reaktion`) into
   "Competencies" above.
2. Create `src/<chapter>/chapter.yaml` and list the folder in `chapters` of `src/app.yaml`.
3. One page file per competency with the sections `warum`, `regel`, `beispiel`, `uebung`; list the pages in
   `chapter.yaml` in reading order.
4. A prerequisite of another strand or outside the app's scope: a recap page before it, or a link to its page on the
   map in the page's text.
5. `npx lernapps check`, then commit.

## Rules learned from mistakes

- Texts of quiz-type exercises (`number`, `single-choice`, …) may contain `$…$` formulas, but the end-to-end test "one
  <math> per formula" does not count them yet (issue lernapps/app-templates#47) and fails the check. Until that is fixed:
  write formulas in the question text with Unicode subscripts and an arrow (`x H₂ + O₂ → 2H₂O`). A `formula` block above
  the question is not used: on a phone it scrolls out of sight.
