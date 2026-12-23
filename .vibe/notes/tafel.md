# For chapter authors: before-and-after board and lab experiments

Plan: `.vibe/plans/03-drei-kapitel.md` (approved 2026-12-23; its rules apply). Binding sources: `git fetch origin vorgaben`, then
`git show FETCH_HEAD:konzepte/epic/regeln.md` (and `konzepte/C-02-versuch.md`, `konzepte/daten/stoffe.yaml`).

## Vorher-Nachher-Tafel

No own component: it is the platform `table` block with the word equation in a `text` block below it
(vorgaben, konzepte/README.md). The runtime has no profile or board block.

Checked at 360 px: it fits only with exactly three columns and short headers and cells. Copy this shape:

```yaml
- type: table
  caption:
    de: "Stoff · Vorher-Nachher-Tafel: Kupfer und Schwefel werden erhitzt"
    en: "Substance · before-and-after board: copper and sulfur are heated"
  header:
    - { de: Was, en: What }
    - { de: Vorher, en: Before }
    - { de: Nachher, en: After }
  rowHeaders: true
  rows:
    - - { de: Name, en: Name }
      - de: |-
          Kupfer\
          Schwefel
        en: |-
          copper\
          sulfur
      - { de: Kupfersulfid, en: copper sulfide }
    - - { de: Farbe, en: Colour }
      - de: |-
          rötlich (Kupfer)\
          gelb (Schwefel)
        en: |-
          reddish (copper)\
          yellow (sulfur)
      - { de: blauschwarz, en: blue-black }
- type: text
  text:
    de: "**Wortgleichung:** Kupfer + Schwefel → Kupfersulfid"
    en: "**Word equation:** copper + sulfur → copper sulfide"
```

- Left (Vorher) the starting substances, right (Nachher) the products. Several substances: one line each in the cell
  (a trailing `\` in a `|-` block is the line break).
- Rows: Name, Aussehen/Farbe, one property that changed. At most one more row; never a fourth column.
- Stoff-Steckbrief rows keep this order, only those the page has introduced: Aussehen, Zustand bei 20 °C, Leitet Strom,
  Löslich in Wasser, Schmelztemperatur, Siedetemperatur, Dichte, Gefahr.
- Arrow "→" reads "reagieren zu" (say so where it is introduced, page `reaktionen/reaktionen`); reversible: "⇌".
- Values: from `konzepte/daten/stoffe.yaml`, check each one you use at its source.
- A table is no exercise material: an exercise that needs a board brings its own `table` in its `material` if the type
  allows it, else it states the facts in its text.

## Three levels

Every picture or table says its level first: "Stoff · …", "Teilchen · …" or "Formel · …" (English "Substance",
"Particle", "Formula").

## Lab experiment

Show it with C-02 `VersuchAnzeige` (in `src/components/`); how, with YAML: `.vibe/notes/komponenten.md`.

```yaml
- type: section
  id: versuch
  title: { de: Versuch, en: Experiment }
  blocks:
    - type: vue-component
      component: VersuchAnzeige
      props: # see komponenten.md
```

- First a short story, then what one sees, then what one operates. The explanation follows in the next sections.
- The sentences name only what one sees or hears (and balance or thermometer readings); "abgekühlt" is not observable.
- Nothing C-02 or C-01 shows is drawn or built a second time. A missing part (C-02: stopper; C-01: collisions,
  `regler`, stopwatch) is a task of the plan; until it is done, leave a comment `# OFFEN C-0x <id>` and report it.
- Pictograms in `src/images/` for figures outside the component: `schutzbrille.svg`, `ghs02.svg`, `ghs05.svg`,
  `ghs07.svg`, `ghs09.svg` (public domain; sources in `konzepte/daten/piktogramme/nachweis.yaml`), each with the word.
- No amounts or instructions for dangerous experiments; Knallgas and fat fire are only shown.

## Parallel work

- Edit only your chapter's page files and your `chapter.yaml` (selfAssessment). Not `app.yaml`, not other chapters.
- Shared data: none in `src/data/` yet. If a `generated` exercise needs records, make
  `src/data/<your-chapter-id>-<name>.yaml`.
- Exercise ids are unique within a page; `definition` terms are defined once in the app (owner: see plan).
- Check: `npx vp build`, then `npx vp check --fix`, look at 360 px with `npx --no -- lernapps screenshots`.
- Commit only your own files (`git add <paths>`), never `git add -A`.
