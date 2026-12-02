---
name: lab
description: Lab look and voice for polished-artifacts, modelled on Engram's research blog. Load after polished-artifacts:core when the user picks the Lab look. White paper, Source Serif body, Geist headings, one green accent, Okabe–Ito figures, sidenotes, and a lab-report writing voice.
---

# Lab look

Paste `tokens.css` (this folder) at the top of the page's `<style>`. Use only its `--pa-*` tokens. Type, spacing and the neutrals come from engram.com's blog stylesheets (sampled 2026-12-02). The five categories are the colours its figures use: Okabe–Ito blue, bluish green and reddish purple, the site's own orange `#e66101`, and a warm grey. The pink and grey are darkened just enough to reach 3:1 on `--pa-surface`. The site has no dark theme, so the dark values are derived: warm near-black paper and lighter versions of the same hues.

This look also sets how the page is written. Follow Voice below for every sentence on the page.

## Never
No Engram name, flower logo or wordmark, and no opener that names the company. Both faces are open (OFL) and load from Google Fonts, so nothing is substituted.

## Type
- Body: Source Serif 4 (`--pa-font-sans`, the body face in this look despite its name). Headings and all page chrome (date, byline, contents, sidenotes, figure labels, legends, axis text, controls): Geist (`--pa-font-display`). This replaces core's body-face rule for labels. Core's 12px minimum and sentence case still hold.
- Scale: h1 36/43 weight 400 with -0.015em tracking, h2 24/32 weight 500, h3 20/27 weight 500, body 18/29, figure captions 16/24 in the serif. Chrome text is 13–14px Geist. Under 768px h1 drops to 30/36.
- Bold body text is weight 600, used for run-in paragraph heads ("**Low-rank limit.**") and little else.

## Layout
- Core's page grid (`layout.css`): the column is `--pa-col` 710px (the site's article measure) under 1200px and `--pa-col-wide` 840px (its lead-figure width) from 1200px, with a 360px `--pa-rail` for sidenotes from 1440px.
- Opening order, left-aligned: date line (13px Geist, `--pa-text-2`, 0.04em tracking), h1, subtitle (18px serif, `--pa-text-2`), byline (13px Geist, names in `--pa-text`), the lead figure, then the TLDR and the contents list. `--pa-space-7` above the date line.
- Gaps: 48px above each h2 and 16px below, 32px above each h3 and 8px below, 24px between paragraphs, 32px above a figure and 48px below, `--pa-space-7` above the appendix. Margins do not collapse between blocks in core's grid, so give paragraphs, lists, inline sidenotes and `<pre>` `margin: 0 0 24px` and set the rest as the difference: `h2 { margin: 24px 0 16px; } h3 { margin: 8px 0 8px; } figure { margin: 8px 0 48px; }`.
- Motion tokens come from the site's stylesheets: `cubic-bezier(0.4, 0, 0.2, 1)` for state changes, `cubic-bezier(0.22, 1, 0.36, 1)` to enter, CSS ease-in-out to exit, and 140, 180, 420 and 850ms durations. Motion is quiet: hover and focus transitions, and figures that update in place as the reader moves a control. No scroll reveals.

## Surfaces
- `--pa-bg` is white paper. Figures sit directly on it, without a panel.
- `--pa-surface` holds code blocks, the citation block and a figure that mocks an app window, with `--pa-radius` (4px) corners and 16px padding. No shadows, no borders on surfaces.
- Never a surface inside a surface, and never a small filled `div` or `span` (a chip or tag): core's lint counts it as a pill.

## Components
- TLDR: a 13px Geist "TLDR" label, then a `<ul>` of three bullets in the serif. No box.
- Contents: an `<ol>` of section links in 13px Geist `--pa-text-2`, each item marked by a 4px dot in `--pa-border`, h3 entries indented 13px. A 1px `--pa-border` rule goes below it, with 24px of space on each side of the rule. It stays inline at the top, because core's rail holds the sidenotes.
- Sidenotes: each a `.pa-aside` after its paragraph, one to three sentences and shorter than that paragraph, so the rail leaves no gap (core's `asideGaps`), in 14/21 Geist `--pa-text-2`, laid out as `grid-template-columns: 16px 1fr` with the number in `--pa-interactive` and tabular numerals. Under 1440px they sit inline with a 1px `--pa-border` left rule and 12px padding. In the rail they have no rule. The marker in the text is a Geist `<sup>` link in `--pa-link`.
- Links: `--pa-link` with a 1px underline offset 3px.
- Figure: a label above it ("Figure 3: Theory predicts capacity") in 16/22 Geist weight 600 `--pa-text`, and a `<figcaption>` below it that states the takeaway with its number. Number figures in order and refer to them by number in the text. Wide figures take `.pa-span`.
- Controls: range inputs with `accent-color: var(--pa-interactive)` and a 13px Geist label that shows the value in tabular numerals ("Step 3,981"). Option toggles are `<button>`s in 12px Geist, 1px `--pa-border`, the pressed one on `--pa-surface`.
- Readout: next to an interactive chart, label and value rows in 13px Geist ("Rank 128 · Stored 23.9 KB · 0.97 bits per parameter"), values in `--pa-text` with tabular numerals.
- Key figure: the number at 36px Geist weight 400 with tabular numerals, a 14px Geist label in `--pa-text-2` below.

## Math and code
- Math is TeX rendered by KaTeX to native MathML, so no KaTeX stylesheet or font files load: `import katex from "https://cdn.jsdelivr.net/npm/katex@0.19.1/+esm"`, then `katex.renderToString(tex, { output: "mathml", displayMode })`. Style it with `math { font-family: "STIX Two Math", "Cambria Math", math; } math[display="block"] { margin: 0 0 24px; overflow-x: auto; }`.
- Before a long derivation, put a link that skips to its result.
- Inline code at 0.85em in `--pa-font-mono`. Code blocks and the BibTeX citation block are `<pre>` on `--pa-surface` at 14/21.

## Charts
- Recharts or D3. `--pa-cat-1` (blue) is the series the page is about, such as the prediction. `--pa-cat-5` (grey) is the baseline or "the rest". A predicted curve is a dashed 2px line over the measured points, in the same colour.
- The accent green marks links and controls. A figure with a slider or toggle beside it uses cat-1, cat-2, cat-4 and cat-5 before cat-3, so the green series is not read as the control.
- A continuous scale (rank, depth, step) uses viridis from `d3-scale-chromatic`, keyed by a labelled gradient bar.
- Axis ticks 13px Geist `--pa-text-2`, axis titles 14px. A legend sits centred above the chart in 12px Geist with 14px swatches, in series order.

## Diagrams
Paste core's `mermaid.css` after this look's tokens. Add `pre.mermaid svg { font-family: var(--pa-font-display); } pre.mermaid svg .node rect { rx: 4px; ry: 4px; }`.

## Voice
The prose reads like a research team writing up an experiment for technical readers: a question, a theory, a test of the theory, and what it is good for.

- Answer first, as core requires, but in the subtitle: the h1 names the result or question as a phrase of at least four words, which core's lint requires ("Predicting adapter size for any dataset"), and the subtitle states the answer as one sentence. Each TLDR bullet is one finding, with its number where there is one.
- The first paragraph gives one plain sentence of context (what the team does and why the question came up), then prior work, then the question itself as a sentence ending in a question mark.
- Section headings are short topics or questions ("How much can an adapter store?"). Pair h3s as "X, in theory" and "X, in practice" when a section states a claim and then tests it. The section's first sentence gives its takeaway, and the figure caption repeats it with the number.
- "We" means the page's authors. Use it only for work the user's own team did. A page about other people's results names them or says "the authors", and never claims a run nobody made.
- Every prediction is followed by the measurement that tests it and how close it came: "Our predictions match the measured rank within 5%."
- A hedge carries a size ("around 0.5–1.4 bits per parameter", "within 0.4%"), never a bare "may" or "somewhat".
- A caveat sits where it applies, in one sentence that says what the assumption costs: "This is unrealistic, but it gives conservative worst-case estimates."
- Numbers keep their units, and a result comes with one worked example (a specific rank, module and size).
- Define a term in the sentence that first uses it, or in a sidenote. Derivations and setup details go in lettered appendices ("A: Theory", "B: Experimental setup"), linked from the text.
- Sentences are mostly medium-length and declarative, with a short one now and then to land a point. Humour is rare, a parenthetical aside at most once or twice a page ("(surprising!)"), never in a heading.
- The page closes with Conclusion (what was built and what it makes possible, then the broader question it opens, in a short paragraph or two), then Acknowledgements, Citation (BibTeX) and the appendices.

## References
- [Predicting LoRA size for any dataset](https://engram.com/blog/lora-size), the model for the look and voice
- [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) and [Geist](https://fonts.google.com/specimen/Geist)
- [Okabe–Ito palette](https://jfly.uni-koeln.de/color/)
