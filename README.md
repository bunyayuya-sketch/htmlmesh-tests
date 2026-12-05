# HTMLMesh tests

Example pages and a benchmark for two `HTMLMesh` issues in three.js
(`examples/jsm/interactive/HTMLMesh.js`).

- `wrap/`: wrapped text is drawn on one line (mrdoob/three.js#35796)
- `resize/`: the texture stops updating after the element changes size (mrdoob/three.js#35842)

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
| `HTMLMesh.cache.js` | the PR with the line breaks cached per text node (`WeakMap`, reused while the text and the node's line rects are unchanged; a cache hit allocates nothing), the search starting at the expected end of the line (length of the previous line) instead of `start + 16`, and the font and fill style set once per text node. Same pixels as the PR |
| `HTMLMesh.canvas.js` | `HTMLMesh.cache.js`, plus `context.letterSpacing` from CSS, `context.wordSpacing` for `text-align: justify` (the width of the line rect minus `measureText()`, divided by the spaces of the line, computed once per cached line; lines with Han, Hiragana or Katakana are not stretched), and `context.direction = 'rtl'` drawn at the right edge of the line rect for `direction: rtl`. One `fillText()` per line, no `Intl.Segmenter` |
| `compare.html` | the DOM next to the textures (including `HTMLMesh.canvas.js`), and a pixel diff of the PR vs `HTMLMesh.segmenter.js` |
| `bench.html` | time of `HTMLTexture.update()` (median of 21 runs) and number of `fillText()` calls for a lil-gui panel, 150 short lines (no wrapping), 10 and 150 wrapping paragraphs (English and Japanese, 400px wide), and the 150 paragraphs with `text-align: justify` |
| `surrogate.html` | draws three texts with emoji and CJK Extension B characters (surrogate pairs) with the PR and `HTMLMesh.canvas.js` at every width from 20 to 200px (`word-break: break-all`), and counts the drawn lines that contain a lone surrogate (a pair split between two lines) |
| `edge.html` | an Arabic paragraph, `white-space: pre-wrap`, `line-height: 1`, 16px text, Korean and Chinese, soft hyphens and a long word, drawn with dev, the PR and `HTMLMesh.canvas.js` next to the DOM |
| `cache-check.html` | changes the text (same text nodes), the width, the font size, `letter-spacing` and `text-align` between updates of `HTMLMesh.canvas.js`, and compares each texture with the PR (no cache), or with a new `HTMLMesh.canvas.js` instance on a clone of the element where the two differ by design (`letter-spacing`, justify). Also times an update right after the text of all 150 paragraphs changed (a cache miss every time) |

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

#### Quest 3 and Chrome on Linux, with `HTMLMesh.cache.js` and `HTMLMesh.canvas.js`

Same bench, Quest 3 (Oculus Browser 157 / Chrome 157, over USB with remote
DevTools) and Chrome 158 on Linux (not headless), median of three runs
(`wrap/results/summary-quest3.txt`, `wrap/results/summary-chrome158-linux.txt`,
raw output in `wrap/results/bench-quest3-*.txt` and
`wrap/results/bench-chrome158-linux-*.txt`). The timings of the cached
variants are for an update where the text and the layout didn't change, which
is the common case when the texture is redrawn on pointer events; the first
update costs about as much as the PR (a bit less: the search needs fewer
probes per line).

| panel | | dev | PR | measureText | Range per word | one `fillText()` per line | PR + fallback | cache | canvas |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| lil-gui (no wrap) | Quest 3 | 2.6 | 2.5 | 2.6 | 2.6 | 2.5 | 2.6 | 2.6 | 2.7 |
| 150 short lines (no wrap) | Quest 3 | 8.5 | 9.1 | 9.0 | 9.5 | 9.3 | 9.3 | 9.4 | 9.1 |
| 10 paragraphs | Quest 3 | 0.8 | 3.6 | 3.4 | 19.6 | 7.2 | 3.5 | 1.0 | 1.0 |
| 150 paragraphs | Quest 3 | 10.7 | 53.8 | 49.1 | 247.3 | 117.1 | 49.9 | 12.4 | 12.7 |
| 150 paragraphs, justify | Quest 3 | 10.7 | 53.9 | 49.0 | 238.0 | 116.7 | 242.3 | 12.4 | 13.5 |
| 10 paragraphs | Chrome, Linux | 0.2 | 0.7 | 0.9 | 2.2 | 1.4 | 0.7 | 0.2 | 0.2 |
| 150 paragraphs | Chrome, Linux | 2.4 | 10.3 | 12.4 | 34.6 | 21.3 | 10.9 | 2.7 | 2.8 |
| 150 paragraphs, justify | Chrome, Linux | 2.4 | 10.2 | 12.3 | 34.7 | 21.3 | 36.7 | 2.7 | 3.0 |

- `cache` gives the same pixels as the PR in all cases. `canvas` gives the
  same pixels as the PR (and as "PR + fallback") except with justify.
- On the Quest, `new Intl.Segmenter( undefined, { granularity: 'word' } )`
  (resolved locale `fr` there) splits Japanese into one segment per character:
  65 segments for the Japanese paragraph of the bench, 45 in Chrome on
  desktop, and 35 on the Quest with `'ja'`. That's why "Range per word" makes
  6,975 `fillText()` calls there instead of 5,550.
- `compare.html` with `HTMLMesh.canvas.js` (`wrap/results/compare-chrome-canvas.png`,
  Chrome on Linux): same as the DOM for justify, letter-spacing and the
  wrapped Arabic line. Chinese and Japanese lines with `text-align: justify`
  are drawn as in the PR (not stretched), as the browser justifies them
  between characters. Single-line RTL text nodes still use the existing code
  path. `context.wordSpacing` and `context.letterSpacing` are checked with
  `'wordSpacing' in context`; not tested in Safari or Firefox.

#### Windows and Android, and checks of `HTMLMesh.canvas.js` (2026-12-05)

Same bench, Chrome 158 (headless) on Windows and Chrome 158 on Android (OPPO
Find X8 Ultra, over adb with remote DevTools), median of three runs
(`wrap/results/20261205/summary.txt`, raw output in
`wrap/results/20261205/bench-*.txt`).

| panel | | dev | PR | cache | canvas |
|---|---|---:|---:|---:|---:|
| 10 paragraphs | Chrome, Windows | 0.3 | 1.1 | 0.3 | 0.3 |
| 150 paragraphs | Chrome, Windows | 3.5 | 17.2 | 3.9 | 4.1 |
| 150 paragraphs, justify | Chrome, Windows | 3.3 | 16.2 | 3.8 | 4.2 |
| 10 paragraphs | Chrome, Android | 0.3 | 1.2 | 0.2 | 0.2 |
| 150 paragraphs | Chrome, Android | 4.0 | 11.3 | 2.4 | 3.1 |
| 150 paragraphs, justify | Chrome, Android | 4.0 | 13.1 | 3.5 | 3.7 |

- Same pixels as in the Quest 3 and Linux results: `cache` = PR everywhere,
  `canvas` = PR except with justify.
- `cache-check.html`: all the textures match, on Windows and Android. An
  update right after the text of all 150 paragraphs changed (ms, median of
  21 updates, one run): Windows dev 6.8, PR 19.7, `canvas` 15.9; Android dev
  13.2, PR 49.0, `canvas` 39.6 (`wrap/results/20261205/cache-check-*.txt`).
- `surrogate.html`: no surrogate pair is split, with the PR and `canvas`:
  3,738 lines on Windows and 3,519 on Android, 0 split
  (`wrap/results/20261205/surrogate-*.txt`).
- `edge.html` on Windows (`wrap/results/20261205/edge-chrome158-windows-headless.png`):
  `canvas` differs from the PR only on the second Arabic line, where it
  matches the DOM. Line breaks at soft hyphens are not handled by either.

## resize/

| file | what it is |
|---|---|
| `grow.html` | adds four lines to the element after the `HTMLMesh` is created. Logs the canvas size, geometry size and `gl.getError()` for each render. Expected on r187: `0, 1281, 1281` and the mesh keeps showing "First line" |
| `grow-workaround.html` | the same, with `update()` wrapped from outside: after a size change it calls `Texture.prototype.dispose.call( texture )` and swaps in a new `PlaneGeometry`. Expected: `0, 0, 0` |
| `cycles.html` | 20 grow/shrink cycles with the workaround. Logs the number of GL errors and `renderer.info.memory` |
| `lil-gui-collapse.html` | a lil-gui panel set up like `webxr_vr_sandbox`, rendered through `HTMLMesh`, then `gui.close()` (same as clicking the title). Expected on r187: the plane shows the old rows with the collapsed title drawn below them |
| `lil-gui-collapse-workaround.html` | the same with the workaround. Expected: only the title bar |
| `HTMLMesh.resize.js` | `HTMLMesh.js` from three.js dev at 8c808ac with the proposed fix (`htmlmesh-resize.patch`): `HTMLTexture.update()` disposes the texture when the canvas size changes and dispatches a `resize` event, and `HTMLMesh` copies a new `PlaneGeometry` into its geometry on that event (the geometry object stays the same) |
| `grow-webgpu.html` | `grow.html` with `WebGPURenderer` (`?impl=r187` or `?impl=fix`). With SwiftShader (the default of headless Chrome 158) it runs on the WebGL2 backend: r187 keeps showing "First line", the fix shows all four added lines. For the WebGPU backend, see below |
| `cycles-webgpu.html` | 20 grow/shrink cycles with `WebGPURenderer` (`?impl=r187` or `?impl=fix`). Logs the backend, `renderer.info.memory`, console warnings and errors, and WebGPU validation errors (`uncapturederror`) |
| `grow-fix.html`, `lil-gui-collapse-fix.html`, `cycles-fix.html` | `grow.html`, `lil-gui-collapse.html` and `cycles.html` with `HTMLMesh.resize.js` instead of a workaround. Results in Chrome 158 (headless): `0, 0, 0` with the geometry height following the canvas (0.031 → 0.109), only the title bar after `gui.close()`, and 0 GL errors in 20 cycles with `renderer.info.memory` at 1 geometry and 1 texture |
| `bench.html` | time of `update()`, `render()` and a 1-pixel `readPixels()` (so the upload is included) with `HTMLMesh.js` of r187 and `HTMLMesh.resize.js`, interleaved on the same panel: when the size doesn't change, and when a line is added or removed before each update |
| `xr-grow.html` | an immersive-vr session (`?impl=r187` or `?impl=fix`): four lines are added during the session and removed again, then the session ends and the page shows, per phase, the time of `render()` + `gl.finish()`, the frame with the new texture, GL errors and the plane height. With a headset, press the button; without one, it runs on an emulated Quest 3 (IWER 2.9.2 from jsDelivr) |
| `index.html` | links to all the pages above, for opening them on a phone or a headset |

Screenshots from Chrome 158 (headless) are in `resize/results/`.

#### Android and timing (2026-12-05)

Chrome 158 on Android (OPPO Find X8 Ultra, over adb with remote DevTools),
one run of each page (`resize/results/20261205/*-android.txt` and `.png`):

- `grow.html`: `0, 1281, 1281`, and the geometry height stays 0.031.
  `grow-fix.html`: `0, 0, 0`, and the height goes from 0.031 to 0.109.
- `lil-gui-collapse.html`: after `gui.close()` the old rows stay, with the
  title bar below them. `lil-gui-collapse-fix.html`: only the title bar.
- `cycles-fix.html`: 0 GL errors in 20 cycles, `renderer.info.memory` at 1
  geometry and 1 texture.

`bench.html`, ms per update, median of three runs
(`resize/results/20261205/summary.txt`, raw output in
`resize/results/20261205/bench-*.txt`):

| | | r187 | fix |
|---|---|---:|---:|
| same size | Chrome, Windows (headless) | 13.5 | 13.5 |
| size changes | Chrome, Windows (headless) | 12.9 | 13.9 |
| same size | Chrome, Android | 5.7 | 5.6 |
| size changes | Chrome, Android | 8.0 | 11.2 |

With size changes, half of the r187 updates fail with `GL_INVALID_VALUE`
(the canvas grew), so its times there are not comparable.

WebGPU backend: headless Chrome 158 on Windows with the GPU
(`--enable-unsafe-webgpu --ignore-gpu-blocklist` instead of SwiftShader),
`resize/results/20261205/*-webgpu-*-gpu.*`:

- `grow-webgpu.html?impl=r187`: no error, but the plane keeps its height
  (0.031) and shows only the top of the new canvas.
  `?impl=fix`: all five lines, and the height goes from 0.031 to 0.109.
- `cycles-webgpu.html`: no warnings or validation errors with either version.
  With the fix, the texture memory in `renderer.info.memory` matches the last
  canvas (200 × 129) instead of the first one, with the same number of
  textures as r187.
- The same two pages on the WebGPU backend of Chrome 158 on Android (OPPO
  Find X8 Ultra) give the same results (`*-webgpu-*-android.*`).

immersive-vr session on an emulated Quest 3 (IWER), headless Chrome 158 on
Windows, with SwiftShader and with the GPU (`xr-grow-*-iwer-*.txt`):

- `xr-grow.html?impl=r187`: one GL error when the four lines are added, and the
  plane keeps its height (0.031). `?impl=fix`: no GL error, and the plane
  height goes to 0.109 and back to 0.031.
- The frame times in the emulator (under 1 ms, also for the frame with the new
  texture) are not a measure of a headset.

The pages load r187. The texture upload code of `WebGLRenderer`
(`WebGLTextures.js`) hasn't changed on dev since r187.

`grow-fix.html`, `lil-gui-collapse-fix.html` and `cycles-fix.html` give the
same results on Windows and Android with an `HTMLMesh.js` that has both #35796
and the proposed fix (the two patches apply to dev without conflict), and with
that file `wrap/bench.html` gives the same pixels as #35796 on Windows.

## License

The `HTMLMesh.*.js` files are from three.js (MIT, see `LICENSE-three.js.txt`).
