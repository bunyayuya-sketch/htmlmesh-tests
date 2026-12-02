# HTMLMesh tests

Example pages and a benchmark for two `HTMLMesh` issues in three.js
(`examples/jsm/interactive/HTMLMesh.js`).

- `wrap/`: wrapped text is drawn on one line (mrdoob/three.js#35796)
- `resize/`: the texture stops updating after the element changes size (not filed yet)

All pages load three.js r187 from jsDelivr through an import map, so they only
need a static server.

## Run

```sh
npx serve .
# or: python -m http.server 8000
```

Then open the pages below (for example `http://localhost:8000/wrap/compare.html`).

## wrap/

| file | what it is |
|---|---|
| `HTMLMesh.dev.js` | `HTMLMesh.js` from three.js dev at 8c808ac (before the PR) |
| `HTMLMesh.pr.js` | the same file with #35796: draws each line of a wrapped text node, finding line ends with `Range` and a binary search |
| `HTMLMesh.measure.js` | the `getLines()` approach of AdaRoseCannon/aframe-htmlmesh#11 with words from `Intl.Segmenter` instead of `split( ' ' )`: fills each line while `measureText()` fits in the width of the text node, and draws the lines from the top left of the text node (without the 1.01 width factor of #11) |
| `HTMLMesh.segmenter.js` | the html2canvas approach (`src/css/layout/text.ts`): words from `Intl.Segmenter` (graphemes when `letter-spacing` is set), each word drawn at its own `Range` rect; a word that still wraps is split into graphemes |
| `HTMLMesh.segmenter-lines.js` | like `HTMLMesh.segmenter.js`, but words whose rects share the same top are joined and drawn with one `fillText()` |
| `HTMLMesh.hybrid.js` | the PR, plus `context.letterSpacing` from CSS, and per-word drawing (as `HTMLMesh.segmenter.js`) only when `text-align` is `justify` or `direction` is `rtl` |
| `compare.html` | the DOM next to the textures, and a pixel diff of the PR vs `HTMLMesh.segmenter.js` |
| `bench.html` | time of `HTMLTexture.update()` (median of 21 runs) and number of `fillText()` calls for a lil-gui panel, 150 short lines (no wrapping), 10 and 150 wrapping paragraphs (English and Japanese, 400px wide), and the 150 paragraphs with `text-align: justify` |

All variants only change text nodes that give more than one client rect.
Single-line text nodes use the existing code path in all files. The
`Intl.Segmenter` objects are created once per module.

### Results

Chrome 158 (headless) on Windows, three r187. ms per `HTMLTexture.update()`,
median of three runs, each the median of 21 updates
(`wrap/results/summary.txt`, raw output in `wrap/results/bench-chrome158-headless-*.txt`).

| panel | chars | dev | PR | measureText | Range per word | Range per word, one `fillText()` per line | PR + fallback |
|---|---:|---:|---:|---:|---:|---:|---:|
| lil-gui (no wrap) | 69 | 1.0 | 1.2 | 0.9 | 1.0 | 1.0 | 0.9 |
| 150 short lines (no wrap) | 2,590 | 3.1 | 3.2 | 3.0 | 3.0 | 3.0 | 3.1 |
| 10 paragraphs | 1,115 | 0.2 | 1.3 | 1.1 | 3.4 | 2.2 | 1.1 |
| 150 paragraphs | 16,725 | 3.5 | 17.7 | 15.7 | 53.7 | 31.7 | 16.1 |
| 150 paragraphs, justify | 16,725 | 3.4 | 15.4 | 16.2 | 50.3 | 29.7 | 52.6 |

`fillText()` calls on the 150 paragraphs: dev 150, PR 450, measureText 450,
Range per word 5,550, one per line 600, PR + fallback 450 (5,550 with justify).
For the two no-wrap panels all variants give the same pixels, and on the 150
paragraphs (no justify) "PR + fallback" gives the same pixels as the PR.

`compare.html` (`wrap/results/compare-chrome.png`), Chrome only:

- PR: same line breaks as the DOM. Lines with `text-align: justify` are drawn
  without the stretched spaces, `letter-spacing` is not drawn, and the period
  of the wrapped Arabic line is placed differently from the DOM.
- measureText: overlaps the first line when a text node starts in the middle
  of a line (the bold text), draws centered and Arabic text left-aligned, and
  breaks the `overflow-wrap: anywhere` URL and the letter-spacing text
  differently from the DOM.
- Range per word: same as the DOM for justify, letter-spacing and the Arabic
  line too.
- Range per word, one `fillText()` per line: like the PR (no justify).
- PR + fallback: same as the DOM for justify, letter-spacing and the Arabic line.
- In all variants, the single-line text node after `</b>` starts with a space
  and is still drawn one space to the left ("endand"), as on dev.

## resize/

| file | what it is |
|---|---|
| `grow.html` | adds four lines to the element after the `HTMLMesh` is created. Logs the canvas size, geometry size and `gl.getError()` for each render. Expected on r187: `0, 1281, 1281` and the mesh keeps showing "First line" |
| `grow-workaround.html` | the same, with `update()` wrapped from outside: after a size change it calls `Texture.prototype.dispose.call( texture )` and swaps in a new `PlaneGeometry`. Expected: `0, 0, 0` |
| `cycles.html` | 20 grow/shrink cycles with the workaround. Logs the number of GL errors and `renderer.info.memory` |
| `lil-gui-collapse.html` | a lil-gui panel set up like `webxr_vr_sandbox`, rendered through `HTMLMesh`, then `gui.close()` (same as clicking the title). Expected on r187: the plane shows the old rows with the collapsed title drawn below them |
| `lil-gui-collapse-workaround.html` | the same with the workaround. Expected: only the title bar |

Screenshots from Chrome 158 (headless) are in `resize/results/`.

## License

The `HTMLMesh.*.js` files are from three.js (MIT, see `LICENSE-three.js.txt`).
