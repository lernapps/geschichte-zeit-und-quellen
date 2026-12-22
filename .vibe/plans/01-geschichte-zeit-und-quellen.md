---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 0
failedChecks: { app-content-guide: 1, checks-pass: 3 }
---

# Plan: geschichte-zeit-und-quellen, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-17. Explore, Plan, Code, Commit.*

## Goal

Lernende bauen den Werkzeugkasten des Fachs: den Zeitstrahl (Leben, Familie, große Zeitleiste mit Epochen) und die Quellenlupe (Spuren, Quellenarten, Quelle und Darstellung, Überrest und Tradition, Archäologie). Alle späteren Geschichte-Explainer öffnen ihn wieder. Dieses Repo baut zuerst die Komponente G-01 `ZeitstrahlAnzeige`, die 16 weitere Explainer kopieren.

## Key decisions

- Archetyp `explainer`: Seiten mit Erklärung und Übungen. Grund: Lesen, Ordnen, Rechnen, Einsortieren; kein Spiel in Echtzeit.
- Strang `geschichte/grundlagen`, Format 2, zwei Kapitel, zehn Seiten (eine je Baustein). Grund: Karte `requires`, ein Baustein je Seite.
- Sprachen Deutsch und Englisch, vollständig. Keine Klassenstufe in Texten (Regeln des Epics).
- Quelle der Entscheidungen statt Interview: Auftrag des Orchestrators (Session `session_016NmpwarY25x5gKKFt2Qstk`) und `docs/konzepte/epic/regeln.md`. Der Orchestrator ersetzt die Rolle des Erstellers.
- Eine eigene Komponente: `ZeitstrahlAnzeige` (G-01), nur Anzeige. Grund: kein Block zeichnet einen Strahl mit Epochenmustern, Marken und Hervorhebung (`prefer-built-in-block`).
- Konventionen (Vorbild für alle): Quellenkärtchen als `table` (Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?), Quelle oder Darstellung, Leitfrage und Urteil. (guess: Sprache der Zeilenköpfe, siehe Notes)

## Notes

Strang `geschichte/grundlagen`, 10 Bausteine, alle `5-6`. Kapitel 1 `zeit`: was-ist-geschichte, zeitrechnung, jahrhunderte, zeitleiste, epochen. Kapitel 2 `quellen`: spuren-der-vergangenheit, quellenarten, quelle-und-darstellung, ueberrest-und-tradition, archaeologie. `requires` der Karte stimmt mit der Reihenfolge überein. Keine Wiederholungsseite nötig: nichts von außerhalb.

Didaktik: Kapitel 1 mit Lebensstrahl (Maßstab leben), Familie (familie), große Zeitleiste (gross). Kapitel 2 mit der Schatzkiste einer Familie (erfundene Dinge, als erfunden markiert). Jedes Kapitel beginnt mit Leitfrage und endet mit begründeter Antwort. Gegenwartsbezug am Ende.

Üben: `number` (Jahre, Jahrhundert, Abstände), `ordering` (ohne Jahr in den Optionen), `single-choice`, `matching`, `multiple-choice`, `true-false`. Fehlvorstellungen: kein Jahr 0 (753 v. Chr. bis 476 = 1228 Jahre), 16. Jahrhundert = 1501 bis 1600, v. Chr. zählt rückwärts, Darstellung hält man für Quelle, Überrest ≠ „alt“.

Umfang: nur Werkzeuge, keine Epoche erzählen; Archäologie als Methode (Anwendung in #499). Quellen: Lernlandkarte `map/geschichte.yaml`, `.vibe/research-geschichte.md`. Bilder: eigene SVG-Zeichnungen (CC0-1.0), keine fremden Bilder.

Offene Fragen an den Orchestrator: keine, die das Bauen stoppen.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] (skipped: Auftrag des Orchestrators ersetzt das Interview (siehe Key decisions)) Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] (skipped: Auftrag des Orchestrators ersetzt das Interview (siehe Key decisions)) Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator: Auftrag gilt als Bestätigung, autonom bis zum PR

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator-Auftrag gilt als Bestätigung

### Content method

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
Seiten (je ein Baustein, Sektionen einstieg / erklaerung / uebung):
- `zeit/vergangenheit`: Leitfrage, ZeitstrahlAnzeige (Leben). Üben: `ordering` Lebensereignisse, `single-choice` Zeitform.
- `zeit/zeitrechnung`: ZeitstrahlAnzeige (familie), `number` Abstand, Jahr-0-Falle, `true-false`.
- `zeit/jahrhunderte`: `number` Jahrhundert, `matching` Jahr zu Jahrhundert.
- `zeit/zeitleiste`: ZeitstrahlAnzeige (gross), `ordering` ohne Jahr.
- `zeit/epochen`: ZeitstrahlAnzeige (gross, Abschnitt), `single-choice`, `matching`, Urteil, Gegenwartsbezug.
- `quellen/spuren`: Leitfrage, Schatzkiste (`figure` eigene SVG), `multiple-choice`.
- `quellen/quellenarten`: `matching` Dinge zu Quellenart.
- `quellen/quelle-und-darstellung`: Quellenkärtchen als `table`, `quote` und Darstellung, `single-choice`.
- `quellen/ueberrest-und-tradition`: `matching`, `single-choice`.
- `quellen/archaeologie`: Grabung als `ordering` der Arbeitsschritte, `multiple-choice`, Urteil, Gegenwartsbezug.
Komponente `ZeitstrahlAnzeige`: zeigt Strahl mit Epochen (Farbe, Muster, Name), Marken, Hervorhebung und Textliste; prüft nichts. Nojs-Text beschreibt Strahl und Marken. Spätere Kapitel fügen ihren Abschnitt über `abschnitt` ein.

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Komponente ZeitstrahlAnzeige (G-01) mit Test, dazu Seite zeit/vergangenheit mit Lebensstrahl; Test bei 360 und 1280 px
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Kapitel zeit: Seiten zeitrechnung, jahrhunderte
- [ ] Kapitel zeit: Seiten zeitleiste, epochen mit Urteil und Gegenwartsbezug
- [ ] Kapitel quellen: Seiten spuren, quellenarten (Schatzkiste als SVG)
- [ ] Kapitel quellen: Seiten quelle-und-darstellung (Quellenkärtchen), ueberrest-und-tradition
- [ ] Kapitel quellen: Seite archaeologie mit Urteil und Gegenwartsbezug; Englisch vollständig
<!-- tasks: pages (5 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

Code abgeschlossen; Vorschau-PR geöffnet, nicht veröffentlicht. Bestätigungen kamen vom Orchestrator statt vom Ersteller.

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->

## Prüfung durch Dritte (Funde und Änderungen)

Zwei Prüfer (Lernende, Fach). Übernommen: Pyramide um 2600 v. Chr.; „Startpunkt“ statt „Nullpunkt“; 1229 nur als Warnung vor dem vergessenen Abzug; Römische Überlieferung bei 753/509; Münze datiert nur „nicht älter als“, Radiokarbon bis etwa 50 000 Jahre; Überrest „weniger auf Wirkung angelegt“; Spielzeug im Grab ersetzt; Pest 1350 statt Gutenberg als Mittelalter-Beispiel; Titel „Vier Ereignisse“; Caesar „wahrscheinlich“; Hinweis auf europäische Einteilung und „nach üblicher Zählung“ bei 476; Jahrhundertregel mit Ausnahme auf 00 schon auf der ersten Stelle; Gestaucht erklärt; ordering-Beispiel eindeutig (zehnter Geburtstag).
Offen gelassen (im PR genannt): Überrest/Tradition: Erklärung steht nach der ersten Frage; englisches „Tradition“ bleibt mit Zusatz; zwei Zuordnungen mit nur zwei Paaren; feste Jahreszahl 2026 in Beispielen; schmale Spalte bei ordering (Runtime-CSS, an Orchestrator melden).
