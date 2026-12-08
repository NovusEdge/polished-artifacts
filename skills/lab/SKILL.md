---
name: lab
description: Lab look and voice for polished-artifacts, a value-for-value copy of Engram's research blog post template. Load after polished-artifacts:core when the user picks the Lab look. Light-only white paper, 620px Source Serif column, Geist chrome, contents sidebar, margin sidenotes, 840px figures with readout panels, and a lab-report writing voice.
---

# Lab look

Lab reproduces the reference blog's post template 1:1: every width, margin, colour and type size comes from its stylesheets (sampled 2026-12-08). Where core and this file disagree, this file wins, and the overrides are listed below.

## Setup
1. Paste `tokens.css` (this folder) at the top of the page's `<style>`, **stopping at the "Pages stop pasting here" comment**. Lab pages are light only: the viewer's dark theme leaves them on white paper, as the reference site does.
2. Paste `post.css` (this folder) after it, in place of core's `layout.css`.
3. Link KaTeX's stylesheet: `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.css">`.

## Never
No Engram name, flower logo or wordmark, and no opener that names the company. Figures carry no corner logo. Both faces are open (OFL) and load from Google Fonts, so nothing is substituted.

## Overrides of core
- Page grid: `post.css`, not `layout.css` or `.pa-page`. The text column is `--pa-col` 620px, figures widen to `--pa-col-wide` 840px from 1100px, sidenotes take `--pa-rail` 240px in the right margin from 1200px.
- Motion: no "Reduce motion" button and no `motion.js`. Motion is CSS transitions and short chart updates, all off under `prefers-reduced-motion`.
- Sources: citations are numbered sidenotes beside the paragraph that cites them, not footnotes at the end.
- Theme: light only (above).
- The TLDR sits in a tinted box, the one filled surface besides code and the readout panel.

## Page structure
```html
<article class="post">
  <header class="hero"><time datetime="…">December 8, 2026</time><h1>…</h1>
    <p class="subtitle">…</p><p class="byline"><span>Written by</span>Names</p></header>
  <figure class="lead-figure fig">…</figure>
  <div class="content">
    <aside class="sidebar"><nav aria-label="Table of contents"><div class="sidebar-label">Contents</div>
      <ol><li data-level="h2"><a href="#id">…</a></li><li data-level="h3">…</li></ol></nav></aside>
    <div class="body">
      <div class="block"><blockquote class="tldr"><p><strong>TLDR:</strong></p><ul>…</ul></blockquote></div>
      <div class="block"><h2 id="…">…</h2></div>
      <div class="block"><p>…</p></div>
    </div>
  </div>
</article>
```
- Every paragraph, heading, list, equation and figure in the body is its own `.block`; `post.css` spaces blocks by what they hold (48px above an h2 and 16px below, 36px and 12px for an h3, 1.2em between paragraphs).
- Contents: one `li` per h2 and h3 with `data-level`. Mark the entry for the heading nearest the top of the screen with `is-active` on scroll (a scroll listener comparing each heading's `getBoundingClientRect().top` with 120px).
- The appendix heading is `<h2 id="appendix">`, followed by h3s "A: Theory", "B: Experimental setup".

## Type
- Body: Source Serif 4 18px, line-height 1.6. Headings and all chrome (date, byline, contents, sidenotes, figure numbers, legends, axes, controls, panels): Geist.
- h1 Geist 400, `clamp(30px, 3vw, 36px)`/1.2, -0.015em. Subtitle 18/1.5 serif `#51554f`. Date 13px Geist `#73736f`, 0.04em tracking. h2 24px/1.35 weight 500 (22px under 768px), h3 20px/1.35 weight 500.
- Bold in body text is weight 600 `#11110f`, for run-in heads ("**Low-rank limit.**") and the one sentence per section that states the result.
- The "Contents" label is 12px uppercase Geist with 0.06em tracking. The site sets it at 11px; Lab raises it to core's 12px minimum, the one deliberate difference.

## Sidenotes
```html
<div class="block"><div class="with-note">
  <aside class="sidenote"><p id="sidenote-1"><span>1</span><a href="…">Paper title</a> (Author et al., 2024)</p></aside>
  <p>… text<sup><a href="#sidenote-1" aria-label="Read sidenote 1">1</a></sup> …</p>
</div></div>
```
The aside comes first in the HTML so it floats beside its paragraph from 1200px; below that it follows the paragraph with a 1px left rule. One aside may hold several numbered `p`s. Asides are citations or one-to-three-sentence asides, in 14/1.5 Geist `--pa-text-2`, the number in `--pa-link`.

## Figures
```html
<figure class="fig" aria-labelledby="f2">
  <p class="fig-number" id="f2">Figure 2: Theory predicts capacity</p>
  <div class="controls">…range input, .toggle buttons…</div>
  <div class="legend">…22×12 svg swatches…</div>
  <div class="layout"><div class="chart" role="img" aria-label="…"></div><div class="details">…</div></div>
  <figcaption>The takeaway, with its number.</figcaption>
  <details class="data"><summary>Data</summary><div class="table-scroll"><table>…</table></div></details>
</figure>
```
- Inside `.body`, wrap the figure in a `.block`. The lead figure (`.lead-figure fig`) sits between the hero and `.content`. Number figures in order and refer to them by number.
- The figure number is 16px Geist 600 in black; it and the caption line up with the text column through `--inset`.
- `.layout` puts a 580px chart beside a 240px `.details` readout panel (1px `#9da39e` border, 4px corners): a head row (`.details-head` with a bold label and a 12px note), an optional `.description`, then a `dl` of label and value rows with tabular numerals. Under 900px the panel drops below the chart. A figure without a readout puts `.chart` directly in the figure.
- Controls: range inputs with `accent-color: var(--pa-interactive)` and a 13px label that shows the value; option toggles are `.toggle` `<button>`s with `aria-pressed`, the pressed one on the TLDR tint.

## Charts
- D3 into `.chart` at real pixel size, redrawn by a `ResizeObserver`. All text and axis lines are black (`.chart` styles do this): ticks 14px (13px under 700px), axis titles 16px weight 500 with the unit in a weight-300 `tspan`. No gridlines.
- Mark classes: `.line` 2px, `.dashed` 1.5px with `4 3` dashes for predictions, `.dot` with a 0.75px black outline, `.shade` for a band at 3.5% black, `.halo` for the selected point. Stroke and fill colours come from `--pa-cat-*`.
- `--pa-cat-1` (blue) is the series the page is about, `--pa-cat-2` (orange) the comparison, `--pa-cat-5` (grey) the baseline. A predicted curve is `.dashed` over measured points in the same colour.
- The accent green marks links and controls, so a figure with a control uses cat-1, cat-2, cat-4 and cat-5 before cat-3.
- A continuous scale (rank, depth, step) uses viridis from `d3-scale-chromatic`; diverging orange runs `#fdb863 #f08a2c #c4520a #7f3b08`.
- Legend centred above the chart, 12px, 22×12 swatches, in series order.

## Math and code
- KaTeX HTML output with its stylesheet (Setup): `import katex from "https://cdn.jsdelivr.net/npm/katex@0.19.1/+esm"`, then `katex.renderToString(tex, { displayMode, throwOnError: false })` into elements whose text is a plain-Unicode fallback. Display math is its own `.block`.
- Before a long derivation, put a link that skips to its result.
- Inline code 0.85em mono. Code blocks are `pre.code`; the BibTeX citation is a `.citation` box with a `.citation-toolbar` ("BibTeX" and a Copy button that calls `navigator.clipboard.writeText` in its click handler).

## Diagrams
Paste core's `mermaid.css` after `post.css`. Add `pre.mermaid svg { font-family: var(--pa-font-display); } pre.mermaid svg .node rect { rx: 4px; ry: 4px; }`.

## Lint
Core's `lint.js` still runs. The sidebar and sidenotes count toward its width check, so a full page passes it; ignore `asideGaps`, which only measures `.pa-page`.

## Voice
The prose reads like a research team writing up an experiment for technical readers: a question, a theory, a test of the theory, and what it is good for.

- Answer first, as core requires, but in the subtitle: the h1 names the result or question as a phrase of at least four words ("Predicting adapter size for any dataset"), and the subtitle states the answer as one sentence. Each TLDR bullet is one finding, with its number where there is one.
- The first paragraph gives one plain sentence of context (what the team does and why the question came up), then prior work with sidenote citations, then the question itself as a sentence ending in a question mark.
- Section headings are short topics or questions ("How much can an adapter store?"). Pair h3s as "X, in theory" and "X, in practice" when a section states a claim and then tests it. The section's first sentence gives its takeaway, and the figure caption repeats it with the number.
- "We" means the page's authors. Use it only for work the user's own team did. A page about other people's results names them or says "the authors", and never claims a run nobody made.
- Every prediction is followed by the measurement that tests it and how close it came: "Our predictions match the measured rank within 5%."
- A hedge carries a size ("around 0.5–1.4 bits per parameter", "within 0.4%"), never a bare "may" or "somewhat".
- A caveat sits where it applies, in one sentence that says what the assumption costs: "This is unrealistic, but it gives conservative worst-case estimates."
- Numbers keep their units, and a result comes with one worked example (a specific rank, module and size).
- Define a term in the sentence that first uses it, or in a sidenote. Derivations and setup details go in lettered appendices, linked from the text.
- Sentences are mostly medium-length and declarative, with a short one now and then to land a point. Humour is rare, a parenthetical aside at most once or twice a page ("(surprising!)"), never in a heading.
- The page closes with Conclusion (what was built and what it makes possible, then the broader question it opens), then Acknowledgements, Citation (BibTeX) and the Appendix.

## References
- [Predicting LoRA size for any dataset](https://engram.com/blog/lora-size), the model for the look and voice
- [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) and [Geist](https://fonts.google.com/specimen/Geist)
- [Okabe–Ito palette](https://jfly.uni-koeln.de/color/)
