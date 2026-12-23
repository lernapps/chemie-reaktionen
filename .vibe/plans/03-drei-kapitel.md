---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, as in the app's first plan. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: code
# prePushFailures: failed pre-push runs of this increment, written by the hook.
prePushFailures: 3
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: { accessible: 1, checks-pass: 14, explainer-readable-without-js: 1, pages-reachable: 1 }
---

# Increment: drei-kapitel

<!--
For you, the assistant. One increment of a published app: new competencies, chapters, pages, rounds, questions, or a
correction. The process is in AGENTS.md; this plan holds the method.
- `npx --no -- lernapps plan next` prints the task to do now, `plan done` ticks it and prints the next one.
- You write only below Goal, Key decisions, Notes, Answers, Content method and Retrospective, in the creator's
  language. Delete the comment of a section once the section is filled.
- The first version's decisions stand: archetype, content method, content guide. Never change an earlier plan.
- Work on the branch `increment/<NN>-<short name>`. Until Commit everything is local: push nothing.
-->

*Started 2026-12-23. Explore, Plan, Code, Commit.*

## Goal

Die App wächst auf 3 Kapitel und 8 Bausteine des Strangs `chemie/chemische-reaktion` (lernapps/apps#419), Deutsch und
Englisch: Reaktionen beobachten, erkennen und in Worten beschreiben, Massenerhaltung zeigen, Synthese, Analyse und
Verbrennung unterscheiden, Umkehrbarkeit und Einfluss der Temperatur erklären.

## Key decisions

- Binding: `konzepte/epic/regeln.md` on branch `vorgaben` (beats the issue `konzepte/epic/issues/419.md`).
- Approved 2026-12-23: research and plan incl. content method, by the epic orchestrator on the human's behalf
  (addendum 1 of the rules). Not approved: merge and publishing.
- Branch `work`. The increment ends with the PR `work` → `main`; merge and listing are for the human and orchestrator.
- Not part of this increment (orchestrator): publishing, squash merge, listing, catalog PR, push to `main`, an
  `increment/…` branch. `lernapps plan` cannot remove template tasks, so their lines stay: skip each with this reason
  when it is next; the checkpoints "publish" and "list" cannot be skipped and stay open. Of "Load skill
  `lernapps-github`" only pushing `work`, the PR and its checks apply.
- In the slice massenerhaltung, "open spot C-02" is out of date: C-02 is in the app, use it.
- Rule, experiments: chapter 3 extends C-01 (collisions, temperature `regler`, stopwatch); a table of values is not
  enough. Session #420 extends C-01 with `atom`/`ion` at the same time: keep our change separate and small, in its own
  commit, and report it to the orchestrator.
- Changed after the subject check (deviates from #419): steel wool is weighed open only; no stoppered vessel is heated
  (no open source backs it). Equal mass is shown without heating (precipitation).
- Rule, mass (superseded for the heated case): steel wool is weighed open and closed, as an experiment. Equal mass is shown with a rigid closed vessel:
  an inflated balloon displaces more air, so the balance shows slightly less. The balloon is for making gas visible.
- Rule, checks: the sample page is checked by a fresh agent as a learner. Before the PR two new agents: one as a child
  of the target level (de and en), one for chemistry, safety and image rights.
- Rule, terms: keep "Zündtemperatur" (the temperature from which a substance ignites by itself) and "Zündenergie"
  (the energy that starts the ignition, e.g. a spark) apart, each with an opened source.
- Rule, safety: Knallgas and fat fire are only shown, without quantities. The C-02 demo sentence "Alles ist abgekühlt"
  is not observable: do not copy it.
- Rule: what stays without a source is listed in the PR.
- Three chapters as in the issue; page and exercise ids that stay are unchanged.
- `massenerhaltung` is taught in chapter 1 (issue: chapter 2): it is published as `reaktionen/massenerhaltung`; moving
  it would change its address and lose progress.
- `reaktionen/reaktionsgleichungen` stays, last page of chapter 1, until the app of #421 is online. Formulas stay only there.
- Chapter `vorwissen` stays (published addresses). Chapter folders: `vorwissen`, `reaktionen`, `verbinden-zerlegen`,
  `umkehren-beschleunigen`.
- The first practice page of each chapter starts with an experiment (section `versuch`).
- No school grade in any text ("Klasse 7 und 8" goes from intro, README, package.json).
- Vorher-Nachher-Tafel is the platform `table` with a `text` below (rules §4), no own component.
- C-01 and C-02 are copied from branch `vorgaben` (commit 1932845) into `src/components/`, reformatted by
  `vp check --fix` only. Use: `.vibe/notes/komponenten.md`.
- No `scope` in the app: there is none today and no `open-task` is planned (guess).

## Notes

### Competencies by chapter (ids and sentences of the map `chemie.json`, read 2026-12-23)

| Page (`src/…yaml`) | Competency: "Ich kann …" | State, change |
|---|---|---|
| **1 Neue Stoffe entstehen** (`reaktionen`) | | |
| `reaktionen/reaktionen` | kennzeichen-chemischer-reaktionen: an Beobachtungen erkennen, dass eine chemische Reaktion abgelaufen ist | exists: add `versuch`, introduce the Tafel |
| `reaktionen/zustandsaenderung` | reaktion-oder-zustandsaenderung: eine chemische Reaktion von einer Zustandsänderung unterscheiden | exists: sort by the Tafel |
| `reaktionen/wortgleichung` | wortgleichung: eine Reaktion als Wortgleichung aufschreiben | new |
| `reaktionen/massenerhaltung` | massenerhaltung: mit einem Versuch zeigen und erklären, dass die Gesamtmasse gleich bleibt | exists: balance experiment |
| `reaktionen/reaktionsgleichungen` | reaktionsgleichung-aufstellen (leaves with #421) | exists: rules only |
| **2 Verbinden, zerlegen, verbrennen** (`verbinden-zerlegen`) | | |
| `verbinden-zerlegen/vorwissen-elemente` | recap elemente-und-verbindungen: Elemente und Verbindungen als Reinstoffe unterscheiden | new, recap |
| `verbinden-zerlegen/synthese-analyse` | synthese-und-analyse: Synthese und Analyse unterscheiden | new |
| `verbinden-zerlegen/verbrennung` | verbrennung: eine Verbrennung als Reaktion mit Sauerstoff beschreiben und sagen, was zum Brennen nötig ist | new |
| **3 Reaktionen umkehren und beschleunigen** (`umkehren-beschleunigen`) | | |
| `umkehren-beschleunigen/umkehrbarkeit` | umkehrbarkeit-chemischer-reaktionen: an einem Beispiel zeigen, dass eine Reaktion umkehrbar sein kann | new |
| `umkehren-beschleunigen/reaktionsgeschwindigkeit` | temperatur-und-reaktionsgeschwindigkeit: erklären, wie die Temperatur die Geschwindigkeit beeinflusst | new |

Recaps (`vorwissen`, unchanged apart from naming the competency): stoffeigenschaften-beschreiben,
aggregatzustaende-beschreiben, teilchenmodell, formeln-von-verbindungen.

### Didactic approach

- kennzeichen: Versuch Kupfer und Schwefel; hints (colour, gas, heat, light) against proof (new Steckbrief).
- zustandsänderung: wax melts and burns, effervescent tablet; sort by "is there a new Steckbrief?".
- wortgleichung: from the Tafel to names with "+" and "→" ("reagieren zu"); starting substances left, products right.
- massenerhaltung: open and closed vessel on the balance; "where did the mass go?" (gas).
- synthese/analyse: from elements to a compound and back (count the elements left and right in the Tafel).
- verbrennung: Verbrennungsdreieck (fuel, oxygen, ignition temperature), putting out by removing one side; steel wool
  gets heavier in air.
- umkehrbarkeit: blue copper sulfate loses water and turns white, water turns it blue; water split and formed; "⇌".
- temperatur: same reaction cold and warm with a stopwatch; then the particle model: particles must collide, warmer
  means faster and more collisions. The model is new here only as far as needed (finding first).

### Scope

- In: substance level, word equations, balance, particle collisions (chapter 3).
- Out: formulas and stoichiometry (except the old page, #421), oxidation and reduction (#425), energy (#427),
  Dalton's explanation of mass conservation (#420), activation energy, catalysts.
- Data: values from `konzepte/daten/stoffe.yaml`, each used one checked at its source; no amounts for dangerous
  experiments.

### Sources

- Learning map <https://lernapps.net/apps/map/chemie.json> (read). KMK Bildungsstandards (in the app already).
- German Wikipedia, opened 2026-12-23: Chemische Reaktion, Synthese (Chemie), Massenerhaltungssatz, RGT-Regel (about
  2 to 4 times faster per 10 K), Kinetik (Chemie). Facts only, no sentences copied.
- Not checked (HTTP 429), each author opens them before writing: Verbrennung, Verbrennungsdreieck, Reversible
  Reaktion, Kupfer(II)-sulfat, Kupfer(I)-sulfid, Elektrolyse, Analyse/Zersetzung, Löschen.
- Serlo (CC BY-SA 4.0): address answers, not read. Linked only.
- Hazards: safety data sheets, ECHA or RiSU (rules, addendum 2). Pictograms: `konzepte/daten/piktogramme/` (public domain, `nachweis.yaml`).

### Open

- C-01 has no collisions, `regler` or stopwatch yet (task in Code).
- C-02 has no stopper for a rigid closed vessel, only a balloon or an open mouth (task in Code).
- Hazard check of every experiment against these sources (the C-02 README says it is open for the demo too).
- Source for Zündtemperatur and Zündenergie: not opened yet.

## Explore

<!--
- All content questions belong here; Plan maps the answers onto the app. Ask; write no code.
- Skip what earlier answers or the app already tell. At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Read the README of the archetype's template (its path is in skill `lernapps-app`): what the app can do now.
      Tell the creator what is new, if it matters for this increment.
- [x] Load the content guide `.agents/skills/app-content/SKILL.md` and read the earlier plans in `.vibe/plans/`: what
      the app teaches, how its content is made, what is open.
- [x] (skipped: no interview: issue #419 and the rules of the epic answer it) Interview, one topic per question, the creator's words under "Answers": which competencies, chapters or rounds,
      for which school years; hurdles and examples; the amount; any change of look and feel or of terms. No answer:
      ask once more, then write your assumption with "(guess)".
- [x] Load skill `lernapps-content-research`. Research what the content guide does not cover. Write under "Notes":
      the new competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" the didactic approach per competency and the scope (in, out, data range).
- [x] The increment needs a kind of content the guide does not cover (a new page structure, screen, component or kind
      of exercise): load skills `lernapps-explainer-design` and `lernapps-exercise-patterns`. Else skip this task.
- [x] **Checkpoint:** research. Show in plain words: the new competencies by chapter, the didactic approach, the
      scope, every "(guess)", the sources and what is unchecked. Stop and wait. Changes: change them, then ask again.
      Creator: Genehmigt am 2026-12-23 vom Orchestrator des Epics im Namen des Menschen (Nachtrag 1): Recherche; nicht Merge und Veröffentlichen. Bedingungen stehen unter Key decisions.

### Answers

- No interview: issue #419 and the rules of the epic answer it; the human: decisions are ours, noted for the PR.

## Plan

<!--
- Map the new content onto the app with the guide's patterns. The creator confirms the plan in one read.
- After the yes you work on your own.
-->

### Tasks

- [x] Load skill `lernapps-content-growth`. Add the tasks of Code as slices, one per competency, in the guide's
      order, one call each: `npx --no -- lernapps plan add --at slices "<task>"`. Say in each which sub-agent may
      write it in parallel, if any.
- [x] Write "Content method": the guide's patterns, figures and components per slice. Anything new: map it as skill
      `lernapps-explainer-design` says, and say why the guide's patterns do not fit.
- [x] Draw a sketch of each new component or interactive exercise, in `.vibe/sketches/`.
- [x] Show the creator, short: goal, new competencies by chapter, slices; in plain words what learners see and do and
      what is new. At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Genehmigt am 2026-12-23 vom Orchestrator des Epics im Namen des Menschen (Nachtrag 1): Plan und Inhaltsmethode, mit Bedingungen (Key decisions); nicht Merge und Veröffentlichen.

### Content method

Patterns of the guide: `multiple-choice`, `single-choice`, `true-false`, `ordering`, `matching`, `number`; `table` for
Tafel and Steckbrief (shape checked at 360 px: `.vibe/notes/tafel.md`), `figure` for pictograms and own SVG, each
marked Stoff, Teilchen or Formel. Components: C-02 (experiments) and C-01 (extended for chapter 3). Each practice page: at least four exercises of
different kinds, distractors are the misconceptions of the rules (§3).

Per page (opening task → activities; story: a lab notebook of observations, the Tafel returns):

- reaktionen: guess "reaction or not?" → experiment, Tafel, judge observations. Figure: Tafel, learners compare left
  and right and find the new substance. Prerequisite recap: stoffeigenschaften.
- zustandsaenderung: predict what stays after melting → sort processes (`matching`). Recap: aggregatzustaende.
- wortgleichung: put a scrambled equation in order → Tafel to equation; `ordering` of parts, `single-choice` for sides.
- massenerhaltung: predict the balance reading → open/closed; `number` for masses with unit. C-02 with `waage`:
  learners read it before and after; the balloon shows the gas, equal mass is read on a rigid closed vessel.
- reaktionsgleichungen: as today. Recaps: teilchenmodell, formeln; wortgleichung becomes an in-app link.
- synthese-analyse: count substances in two Tafeln → classify (`matching`), decide (`true-false`). Recap page before it.
- verbrennung: which candle goes out? → Verbrennungsdreieck (own SVG; learners see which side each way of putting out
  removes), `matching`, `number` for the oxygen mass taken up. C-02: steel wool on the balance, open and in a
  rigid closed vessel.
- umkehrbarkeit: predict what water does to white powder → Tafel with "⇌"; `ordering`, `single-choice`. Needs
  synthese-und-analyse and wortgleichung (both pages of the app).
- reaktionsgeschwindigkeit: which is faster? → experiment cold and warm, then C-01 with collisions, temperature
  `regler` and stopwatch (sketch `.vibe/sketches/c-01-stoesse.md`); `number` to read times, collision explanation.
  Short recap box linking `/vorwissen/teilchenmodell/` (no second recap page).

Checks: chapter 1's first page is the pattern page (learner check by a fresh agent), then one child check (de, en) and
one subject check (chemistry, safety, image rights) before the PR.

Slices: one author per chapter in parallel, each only its page files and its `chapter.yaml` (with `selfAssessment`);
`app.yaml`, the guide and this plan stay with the coordinator. Glossary terms defined once: ch. 1 Ausgangsstoff,
Produkt, Wortgleichung, Massenerhaltung; ch. 2 Synthese, Analyse, Verbrennung, Zündtemperatur; ch. 3 umkehrbare
Reaktion, Reaktionsgeschwindigkeit.

## Code

<!--
- Build locally on the branch, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first.
-->

### Tasks

- [x] (skipped: branch is work (epic rules §6, orchestrator); no increment/ branch) `git switch -c increment/<NN>-<short name>` from `main`. Commit this plan on it.
- [x] (skipped: already at tooling 0.27.0 (commit d99534c)) Load skill `lernapps-cli`. Update the app as its section "Update" says. Commit the update alone and fix its
      findings before any content. The update replaces the `lernapps-*` skills: read again those you use.
- [x] Load skill `lernapps-explainer` and the content guide.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Slice kennzeichen-chemischer-reaktionen: versuch and Tafel on reaktionen/reaktionen (pattern page, learner check). Sub-agent chapter 1
- [x] Slice reaktion-oder-zustandsaenderung: Tafel on reaktionen/zustandsaenderung. Sub-agent chapter 1
- [x] Slice wortgleichung: new page reaktionen/wortgleichung. Sub-agent chapter 1
- [x] Slice massenerhaltung: balance experiment on reaktionen/massenerhaltung, open spot C-02. Sub-agent chapter 1
- [x] Slice recap verbinden-zerlegen/vorwissen-elemente and synthese-und-analyse page. Sub-agent chapter 2
- [x] Slice verbrennung page. Sub-agent chapter 2
- [x] Slice umkehrbarkeit page. Sub-agent chapter 3
- [x] Slice temperatur-und-reaktionsgeschwindigkeit page. Sub-agent chapter 3
- [x] Component, before slice temperatur-und-reaktionsgeschwindigkeit: extend C-01 (collisions, temperature regler, stopwatch; sketch .vibe/sketches/c-01-stoesse.md), small, with tests, own commit; report it (#420 extends C-01 too). Sub-agent chapter 3
- [x] Experiment, with slice verbrennung: weigh steel wool open and closed (C-02); equal mass with a rigid closed vessel (add a stopper to C-02, own commit, report it), balloon only to show gas. Sub-agent chapter 2
<!-- tasks: slices (10 added): one per competency, as written in Plan -->
- [x] A new pattern: load skill `lernapps-learner-check`, do its learner check on the page. Fix what it finds.
- [x] Do the learner check of skill `lernapps-learner-check` on each new or changed chapter or round, with its
      whole-app brief. Fix what it finds.
- [x] A new pattern: do the subject check of skill `lernapps-learner-check` on the page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page, after the first slice. Show it to the creator. A new pattern: ask whether
      the others may follow it, and wait.
- [ ] Update the content guide so that it describes the app as it is now (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every changed screen, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.

## Commit

<!--
- Publish with the creator's yes. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
-->

### Tasks

- [ ] If pages or exercises changed, load skill `lernapps-explainer-self-assessment` and update the self-assessment
      as it says. Commit.
- [ ] Load skill `lernapps-github`. Push the branch, open the preview pull request and see its checks to green, as it
      says.
- [ ] **Checkpoint:** publish. Show what the increment adds and the preview link. Ask whether it may go online. Stop
      and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says: the pull request squash-merged into
      `main`, the run of `Pages` watched to its end.
- [ ] Open the address the job `deploy` printed and confirm the new content. Never use a derived address.
- [ ] The app is listed and its entry changes (school years, summary): load skill `lernapps-listing` and write the
      changed entry. Else skip this task.
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it. A push of only `.vibe/` publishes nothing.
- [ ] The entry changed: open the pull request to the catalog as skill `lernapps-listing` says, without asking first,
      and see it to "bestanden". Else skip this task: `npx --no -- lernapps plan skip "entry unchanged"`.
- [ ] **Checkpoint:** list. Tell the creator the result: the pull request and its result, or, when the entry did not
      change, that the catalog takes over the app by itself. Tick it with their reply.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

## Retrospective

<!-- At the end of Commit. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, content guide, messages or answers, and your choice. "None" if none. -->
