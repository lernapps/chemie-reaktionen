# For chapter authors: before-and-after board and lab experiments

Plan: `.vibe/plans/03-drei-kapitel.md`. Valid once the plan is approved. Binding sources: `git fetch origin vorgaben`, then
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

## Lab experiment while C-02 (and C-01) are missing

Session #418 builds `VersuchAnzeige` (C-02) and `TeilchenAnzeige` (C-01); they arrive later on branch `vorgaben`.
Do not build or imitate them (no component, no drawn apparatus, no step widget). Leave the spot open like this; the page
must teach without the component:

```yaml
- type: section
  id: versuch
  title: { de: Versuch, en: Experiment }
  blocks:
    # OFFEN C-02 kupfer-schwefel (page reaktionen/reaktionen)
    #   gefaess: reagenzglas; geraete: [gasbrenner]; sicherheit: [schutzbrille, abzug, ghs07]
    #   schritt 1: inhalt: Kupferblech über Schwefelpulver; satz: "Unten liegt gelbes Pulver, darüber rötliches Blech."
    #   schritt 2: inhalt: ...; satz: "..."
    - type: figure
      image: images/schutzbrille.svg
      alt: { de: Zeichen „Schutzbrille tragen“, en: Sign “wear safety goggles” }
      caption:
        de: "Sicherheit: Schutzbrille. Den Versuch macht die Lehrkraft unter dem Abzug."
        en: "Safety: goggles. The teacher does this experiment in a fume hood."
      source: "https://commons.wikimedia.org/wiki/File:ISO_7010_M004.svg"
      licence: gemeinfrei
    - type: text
      text:
        de: |
          **Das siehst du:**

          1. Unten liegt gelbes Pulver, darüber rötliches Blech.
          2. …
        en: |
          **What you see:**

          1. …
```

- Marker: a comment line starting `# OFFEN C-02 <experiment-id>` (or `# OFFEN C-01 <id>`) with the props the component
  will need. Also report it: to the coordinator, who lists it under "Open" in the plan.
- The sentences name only what one sees (and balance or thermometer readings); the explanation follows in the next
  sections.
- Pictograms ready in `src/images/`: `schutzbrille.svg`, `ghs02.svg`, `ghs05.svg`, `ghs07.svg`, `ghs09.svg` (public
  domain, Wikimedia Commons; sources in `konzepte/daten/piktogramme/nachweis.yaml`), each always with the word. Another
  one: copy it from vorgaben.
- No amounts or instructions for dangerous experiments.
- The balance ("Waage") is #419's extension of C-02: it waits for C-02 too.

## Parallel work

- Edit only your chapter's page files and your `chapter.yaml` (selfAssessment). Not `app.yaml`, not other chapters.
- Shared data: none in `src/data/` yet. If a `generated` exercise needs records, make
  `src/data/<your-chapter-id>-<name>.yaml`.
- Exercise ids are unique within a page; `definition` terms are defined once in the app (owner: see plan).
- Check: `npx vp build`, then `npx vp check --fix`, look at 360 px with `npx --no -- lernapps screenshots`.
- Commit only your own files (`git add <paths>`), never `git add -A`.
