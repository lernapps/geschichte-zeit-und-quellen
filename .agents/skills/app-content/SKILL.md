---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "Werkzeugkasten: Zeit und Quellen" (`format: 2`, `strand: geschichte/grundlagen`, languages `[de, en]`). It
teaches two tools that every later history explainer reopens: the timeline and the "Quellenlupe" (source card).
It tells no epoch. It is the model for the shared conventions of the epic (lernapps/apps#546) and the origin of the
component `ZeitstrahlAnzeige` (G-01), which 16 other explainers copy.

## Curriculum

Lernlandkarte Geschichte (`map/geschichte.yaml` in lernapps/apps), strand `grundlagen`, ten competencies, all
`gradeBand: 5-6`. Orientation: Kerncurriculum und Lehrplan Hessen, LehrplanPLUS Bayern, Kernlehrplan NRW (see
`.vibe/research-geschichte.md` in lernapps/apps). No grade appears in any learner text, title or description: the
topics are taught in different years per Bundesland. The common rules of the epic are in `docs/konzepte/epic/regeln.md`
of the branch `konzepte/geschichte` of lernapps/app-templates.

## Competencies

Chapter 1 `zeit` (Zeit messen und ordnen):

- `was-ist-geschichte`: page `zeit/vergangenheit`. Ich kann Vergangenheit, Gegenwart und Zukunft unterscheiden.
- `zeitrechnung`: page `zeit/zeitrechnung`. Jahre vor und nach Christus lesen und Abstände rechnen (kein Jahr 0).
- `jahrhunderte`: page `zeit/jahrhunderte`. Jahr, Jahrhundert und Jahrtausend zuordnen.
- `zeitleiste`: page `zeit/zeitleiste`. Ereignisse ordnen und Abstände erkennen.
- `epochen`: page `zeit/epochen`. Die vier Epochen ordnen und ungefähr datieren.

Chapter 2 `quellen` (Spuren und Quellen):

- `spuren-der-vergangenheit`: page `quellen/spuren`.
- `quellenarten`: page `quellen/quellenarten`.
- `quelle-und-darstellung`: page `quellen/quelle-und-darstellung`.
- `ueberrest-und-tradition`: page `quellen/ueberrest-und-tradition`.
- `archaeologie`: page `quellen/archaeologie`.

Exercise ids are `<page>-<what>`, e.g. `zeitrechnung-abstand`.

## Content structure

- Each page: sections `einstieg` (first task or Leitfrage), `erklaerung`, `uebung` (at least one exercise, mandatory).
  The first page of each chapter starts with the `ZeitstrahlAnzeige` and the line "Leitfrage: …". The last page ends
  with a section `urteil` (same question again, answer with reasons: `multiple-choice` for the proofs,
  `single-choice` for the kind of judgement) and `heute` (Gegenwartsbezug).
- Short: at most about 350 words of reading per page. Terms are explained at their first use **on every page**
  (pages open alone) and as `definition` blocks for the glossary.
- Every `ordering` has options without a year or other ordering feature; the years stand in `explanation`/`info`.

## Terminology

- German: simple language (ISO 24495), "du". English: plain English, "you", terms as in Key Stage 3 history.
- Years: "753 v. Chr.", "476", "um 1450"; centuries "16. Jahrhundert". English "753 BC", "AD 476" only where needed.
- Terms: Quelle, Darstellung, Überrest, Tradition (Überlieferung), Sachquelle, Bildquelle, Textquelle,
  mündliche Quelle, Archäologie, Zeitstrahl, Epoche, Jahrhundert, Jahrtausend. "Quellenlupe" is the source card.
- Invented figures are marked "erfunden" ("invented"). Real people speak only with words from sources.

## Exercise patterns

- Jahre rechnen: `number` with `tolerance: 0` and `mistakes` (e.g. 1229 for 753 v. Chr. to 476 → note on year 0).
- Jahrhundert: `number` (e.g. year 1517 → 16) and `matching` year to century.
- Reihenfolge: `ordering`, options without year.
- Einsortieren: `matching` things to source kind; `single-choice` for Quelle or Darstellung.
- Urteil: `multiple-choice` for reasons, `single-choice` for the kind of statement.

## Figures

- Component `ZeitstrahlAnzeige` (`src/components/ZeitstrahlAnzeige.vue`, G-01, display only). Scales `leben`, `familie`,
  `gross`. Epoch colours with patterns (Urgeschichte braun/Punkte, Antike blau/senkrecht, Mittelalter grün/schräg,
  Neuzeit orange/flach). All labels via the prop `texte` in both languages. On `gross` with `ereignisse` a zoomed axis (linear, round years, numbered pins, list below) shows the events; `texte.ausschnitt` is its title (optional).
- Own drawings in `src/images/` as SVG, licence CC0-1.0, source "eigene Zeichnung". No text inside SVG that needs
  translation: use `image: { de, en }` or `labelled-figure`.
- Every picture has its content also as text (`alt`, caption).

## Components

The first page that uses a component says in a short scene what is seen and what can be operated; later pages only name
the task. Names, labels, colours and operation are the same everywhere. One line per component:

| Component (name) | Introduced on | Operation | Terms | Labels |
|---|---|---|---|---|
| `ZeitstrahlAnzeige`, Zeitstrahl / timeline | `zeit/vergangenheit` (scale `leben`; `familie` on `zeit/zeitrechnung`: one box a decade; `gross` on `zeit/zeitleiste`) | read only | Kästchen with ◆ / box; on `gross`: oberer Balken (Epochen) / top bar, schwarzer Strich / black line, genauer Zeitstrahl / exact timeline, numbered list | "Maßstab: mein Leben / meine Familie / großer Zeitstrahl", "Eingetragen:", "Genauer Zeitstrahl", "Beispiele" (bar on `zeitleiste`, `spuren`; "Antike" on `epochen`); approximate years "(Jahr ungefähr)" |
| `labelled-figure`, Bild / picture | `quellen/quellenarten` | read only | markers (numbers or letters) and the list below | legend below the picture, "erfunden" |
| `table` as Quellenkärtchen / source card | `quellen/quelle-und-darstellung` | read only | Quellenlupe / source lens; questions left, answers right | Was? Wer? Wann? Für wen? Warum?; from `quellen/ueberrest-und-tradition` a sixth row "Überrest oder Tradition?" |

## Sources

- Lernlandkarte and research file above. Facts only with a basis; when in doubt, leave out.
- Quotes: only own retellings or public-domain texts, marked as such; no modern translations copied.
- Pictures: own SVG; no photos or textbook pages.

## Adding a chapter or round

1. Add the competencies to the map first (never in this app), then a folder `src/<chapter>/` with `chapter.yaml`.
2. List the chapter in `src/app.yaml`, the pages in `chapter.yaml`, each page names its `competencies`.
3. Start the chapter with the Leitfrage and, if it needs a timeline, a `ZeitstrahlAnzeige` block.
4. Write German and English together. Run `npx vp check --fix`, `npx --no -- lernapps check`, commit.

## Rules learned from mistakes

- An exercise aims only at a mistake that the page has explained before it (also the first task in `einstieg`).
- Show no term, legend entry or card row that the page does not explain.
- Build `ordering` options without a year; a year in an option gives the order away (rule of the epic).
- `explainer-text-load`: after at most four text or definition blocks put an exercise or a figure.
- `ZeitstrahlAnzeige`: `abschnitt` on the scales `leben` and `familie` is the span of the boxes; the epoch bar is
  only drawn on `gross`. Epoch names carry soft hyphens (U+00AD) for 360 px. Years before Christ are negative.
