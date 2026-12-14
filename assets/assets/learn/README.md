# IZO — навчальний розділ (content format)

All learning content lives here and is loaded by `lib/learn/`. Adding a lesson
needs no code change: add `lessons/<id>.json`, its SVGs, and list the id in
`modules.json`. Run `python3 tool/validate_learn.py` before committing; preview diagrams with
`node tool/render_svg.js /tmp/out assets/learn/svg/<file>.svg`.

## Localised text
Every human-readable string is an object `{"uk": "...", "pl": "...", "en": "..."}`.
All three keys are required. Ukrainian is the source language. Inside text you
may use `**bold**` and line breaks `\n`. Nothing else (no HTML, no links).

## Lesson file `lessons/<id>.json`
```json
{
  "id": "iso-01",
  "title": {"uk": "", "pl": "", "en": ""},
  "summary": {"uk": "", "pl": "", "en": ""},     // one sentence, shown in list
  "minutes": 6,                                    // reading time estimate
  "blocks": [ ...see below... ],
  "quiz": [
    {"q": {..}, "options": [{..}, {..}, {..}], "answer": 1, "explain": {..}}
  ]
}
```

### Block types
| type | fields | rendered as |
|---|---|---|
| `heading` | `text` | section heading |
| `text` | `text` | paragraph |
| `bullets` | `items`: [loc, ...] | bullet list |
| `image` | `src` (e.g. `svg/iso-01-axes.svg`), `caption` (loc) | diagram on a light "drawing paper" card, tap to zoom |
| `tip` | `text` | green card "На практиці / W praktyce / On the job" |
| `warning` | `text` | red card "Увага / Uwaga / Caution" |
| `formula` | `expr` (plain string, language-neutral, e.g. `"L = C − 2·T − g"`), `where`: [loc, ...] | monospace formula box with legend |
| `example` | `title` (loc), `given`: [loc], `steps`: [loc], `answer` (loc) | worked example card |
| `table` | `header`: [loc], `rows`: [[loc or plain string]] | scrollable table |
| `tool` | `tool`: one of `level`, `protractor`, `distance`, `calc.offset`, `calc.rolling`, `calc.elbow`, `calc.miter`, `calc.branch`, `calc.slope`, `calc.pipes`; `text` (loc) | button that opens that IZO tool / calculator |
| `terms` | `items`: [{`uk`,`pl`,`en`}] | mini glossary UA / PL / EN |

## SVG diagrams `svg/<lesson-id>-<name>.svg`
* Drawn as a technical drawing on light paper: the app puts them on `#F7F4EC`.
  Do not paint a background.
* `viewBox="0 0 360 240"` (or 360 × up to 360). No width/height in px needed.
* Palette: ink/pipe `#1F2933`; centre lines `#6B7280` dashed `6 3 1 3`;
  dimensions `#1D4ED8` thin (1) with arrows/ticks; highlight `#D97706`;
  welds / attention `#DC2626`; secondary fill `#E5E7EB`.
* Pipes: centreline style for isometrics (stroke 3–4) or double-line for real
  geometry. Isometric axes are at 30° to the horizontal.
* **Text inside SVG must be language-neutral**: numbers, units (mm, °), letters
  and codes only (A, B, C, N, EL, DN, Fr, CL, BL, WN, SO, FW, SW, 1.5D …).
  Explanations go into the caption, which is translated.
* `font-family="sans-serif"`, font-size 11–14. Only simple elements: `path`,
  `line`, `polyline`, `polygon`, `rect`, `circle`, `ellipse`, `text`, `g`.
  No `<marker>` (flutter_svg ignores it: draw arrowheads as polygons, or run
  `node tool/expand_markers.js file.svg` to convert), no CSS `<style>`, no
  filters, no external images, no `foreignObject`.
* Text glyphs: Latin, digits, Greek and common math signs (° ± × − ≤ ≥ ≈ Ø ²).
  No arrows or other symbols as characters (they render as boxes on the web).

## Style of writing
Professional and clear, for a beginner on a site or in a shipyard. Short
sentences. Explain every term the first time. Always give a worked example
with real numbers. No jokes, no childish tone, no emojis.
