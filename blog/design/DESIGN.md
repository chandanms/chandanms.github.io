# Visual system for the blog

Read this before making any figure or post page for this blog. There are two files to use with it:

- `tokens.css` has every color, font, and component class. Link it and don't hard-code hex values.
- `specimen.html` is a working reference with one example of each figure type. Start new figures by copying from it.

The goal is a quiet, editorial look: a white page, near-black ink, light-gray figure panels, and **one accent (blue `#2f5bd8`)** that always marks *the thing the figure is about*. Gray carries most of each figure, and color is reserved for data. If you remove the accent, the reader should be unable to tell what the finding is. The front page (`/index.html` + `/style.css`) keeps its own original styling and does not use these tokens.

To change the accent later, edit `--accent`, `--seq-*`, and `--div-p*` in `tokens.css` and re-run the palette validator.

## 1. Page

- The page is white with a barely visible fade to `#fafaf9` at the bottom (`--page-grad`). Don't add colored backgrounds, glows, or dark sections.
- **Light mode only.**
- Prose **and headings** are serif (`--font-prose`: **Source Serif 4** from Google Fonts) at 18px with a 680px measure (`.post`).
- Figures, captions, and UI controls are sans (`--font-ui`: **Inter**) for legibility at small sizes. Code and tokens use **JetBrains Mono**. All three load from Google Fonts via the `@import` at the top of `tokens.css`. Add the two `preconnect` links (see `specimen.html`) to every page's `<head>`.
- Figures sit on **light-gray panels** (`.figure`, `--surface #f5f5f3`, 12px radius, no border or shadow). Inside `.post` they break out wider than the text, up to 1040px. Use `.figure.narrow` to keep one at prose width. Cards nested inside a panel (feature cards, tooltips) are white (`--card`).
- Links are ink with a thin gray underline that turns blue on hover. Use `<mark>` for a soft blue highlight in prose, sparingly.
- Accent appears in UI chrome only on hover and focus. Figure labels, titles, and findings stay ink or gray.

## 2. Color: assign by role, not by taste

| Token | Hex | Role (mech-interp meaning) |
|---|---|---|
| `--ink` | `#262624` | The object under study, e.g. learned neurons, the trained model, the main series |
| `--accent` | `#2f5bd8` | **Slot 1 / blue.** The finding: the highlighted method, intervention, or feature. Use one accent subject per figure. |
| `--rose` | `#c8325f` | Slot 2: a comparison condition. Also **attention** when components are compared. |
| `--ochre` | `#b07f0a` | Slot 3: a third condition |
| `--teal` | `#1f9a82` | Slot 4: **MLP** when components are compared. Only for lines and bars, and never in a scatter together with rose (the two look alike to colorblind readers). |
| `--ink-3` | `#a3a29d` | Random baselines and controls. Draw them as **hollow** markers. |
| `--ghost` | `#e8e7e3` | The part that was removed, ablated, or undone, and the zero point of the diverging scale |
| `--ink-2` | `#6b6a66` | Secondary text, axis tick labels, legends |
| `--grid` / `--axis` | | Hairline gridlines and zero/baseline lines |

Rules:

- **Slots are fixed.** If rose means "DPO" in one figure of a post, it means DPO in every figure of that post. A color follows its entity. Filtering never repaints anything.
- Scatter plots and dot plots use **at most 3 colored series** (accent, rose, ochre) plus ink and hollow gray. Past that, facet the plot or fold series into "other".
- Text is always ink or ink-2, never a series color. A colored key or mark next to the text carries the identity.
- Don't use red or green to mean good or bad. Show correct vs. wrong with ✓/✗ glyphs (`.card .ok` / `.card .bad`).
- Intervals are **thin whiskers**: a 1.25px vertical line in the series' color at 45% opacity, with round caps and no end ticks, drawn underneath the markers. For a continuous line, use a 10% opacity ribbon instead. Never use wide columns or boxes.

### Continuous scales

- **Sequential (magnitude ≥ 0):** `--seq-0` … `--seq-6` is a blue ramp from near-white to deep navy. Use it for activations, attention weights, and |attribution|. In JS, call `seqColor(v, max)`.
- **Diverging (signed):** rose (−) → `--ghost` (0) → blue (+), using `--div-n3` … `--div-p3`. Use it for signed attribution, ΔW, logit diffs, and cosine similarity. Make the scale symmetric around 0. In JS, call `divColor(v, maxAbs)`.
- **Tokens over text:** set each token's background with `tokenBg(v, maxAbs)`. This is blue (+) or rose (−) with alpha scaled by |v| and capped at 0.6, so the text stays readable. Mark the predicted or focus token with `.tok.focus` (an underline).
- Never use rainbow, viridis, or jet colormaps, and never put a hue at the zero point.

The palette was checked with the dataviz validator: it is colorblind-safe for adjacent pairs, slots 1–3 are safe for every pair, and all four slots are ≥ 3:1 against the gray panel. If you change a hex value, re-run the validator.

## 3. Marks

- Lines are 2px with round joins. Markers have r = 4.5 and a 2px stroke, sit on a 6.5px ring in the panel color (`--surface`) so overlaps stay readable, and have a 12px invisible hit target.
- Bars are thin, with a 3–4px rounded data end and a square base at zero. Leave a 2px gap between adjacent bars and stacked segments.
- Heatmap cells have a 1px gutter in the panel color and rx = 2.
- Gridlines are hairlines in `--grid`, and the zero line is `--axis`. A dashed `--axis` diagonal means "proportional / chance".
- Use **one y-axis**. Never make dual-axis charts.
- **Direct-label selectively**: label the accent series in bold (`.svg-text-strong`) and one or two other series in `.svg-text`. Don't put a number on every point.
- Include a legend when there are 2 or more series. Put it on one row above the plot, built with the `legend()` helper.

## 4. Figure anatomy (top to bottom)

```
Figure 3                       ← .fig-label (small, gray)
Title that says what is shown  ← h3: describe, don't conclude
Model · data · n · method      ← .meta (ink-2)
Optional definition paragraph  ← .def
legend / controls              ← one row
1  Panel title                 ← .panel > .panel-title (.num in ink-3) + .panel-sub
   [chart]
The finding, in one sentence   ← .finding (medium weight; states the conclusion with numbers)
Notes / caveats                ← .notes
```

- Keep conclusions out of the title and put them in `.finding`.
- Use numbered panels (1, 2 or a, b) for multi-panel figures.
- Use `.stats` / `.stat .v.accent` for one or two hero numbers above a chart.
- Every interactive mark gets a tooltip (`hover(node, [[bold], [line]…])`).
- Segmented controls are pill buttons (`.seg`), and the active one is filled with ink.

## 5. Mech-interp components

| Need | Use |
|---|---|
| Feature / latent / neuron | `.feature` card: `.fid` (mono, e.g. `L8 · SAE #2231`), `.fname`, then a token strip |
| Activation over text | `.tokens` > `.tok` spans with `tokenBg` |
| Attention pattern | Lower-triangular grid with the sequential blue scale. Rows are queries and columns are keys, with token labels on both axes. |
| Weight / activation matrix | Diverging grid. Crop to a readable size (about 30px cells) and say so in `.meta` if it's a crop. |
| Per-layer components | Paired bars, rose = attention and teal = MLP, with the layer index on x |
| Intervention sweeps | Ink = learned/selected, accent = highlighted method, hollow `--ink-3` = random control, dashed diagonal = proportional |
| Model outputs | `.card` with `.ans` grid, ✓/✗ glyphs |
| Circuit / architecture diagram | Boxes filled with a pale tint (`color-mix(in srgb, <color> 20%, white)`) and labeled in ink, with 1.5px connectors. Gray for everything except the path or component being discussed, which gets the accent tint. No drop shadows or gradients. |

## 6. Building a new figure

1. Make it a self-contained HTML fragment or page that links `tokens.css` (path relative to the post). Embed the data inline as JSON, e.g. `window.POST_DATA.<fig_id> = {...}`.
2. Copy the helper block (`el`, `div`, `legend`, `hover`, `seqColor`, `divColor`, `tokenBg`) from `specimen.html`.
3. Draw with plain SVG and no chart libraries. Use `viewBox` with `width="100%"` and a `max-width` so the figure scales down.
4. Render it and look at it before calling it done. With headless Chrome:
   `google-chrome --headless=new --hide-scrollbars --window-size=1280,2000 --screenshot=/tmp/f.png file://$PWD/fig.html`
   Check for label collisions, overflow, and text that's unreadable on fills.
5. Run through the checklist: there is one accent subject, slots are consistent with the rest of the post, there are no hard-coded hex values, the title describes rather than concludes, the finding has numbers, every interactive mark has a tooltip, and the file renders cleanly.
