# Chromium Range Height / ClientRects Bug POC

## Overview
This proof-of-concept (POC) demonstrates a measurement inconsistency observed in Chromium-based browsers (Chrome, Edge, etc.) when calculating the height of a DOM `Range` under a specific combination of layout conditions:

- The text flow is **right‑to‑left** (`direction: rtl`).
- The container uses **`white-space: pre-wrap`** (so trailing spaces and line breaks affect layout and wrapping).
- A `Range` is created that begins at a trailing space at the visual end of a line and ends at offset `0` of the next text node (collapsed at the start of the following node).

Under these circumstances, Chromium may return **multiple client rects** for what visually appears to be a single line and/or produce a `getBoundingClientRect().height` that does not match the expected single line height. Other engines (Firefox / WebKit) typically return a single rect whose height matches one line box.

The POC helps illustrate:
1. What the DOM `Range` API returns (`getClientRects()` and `getBoundingClientRect()`)
2. How Chromium's behavior differs in unioning/merging those rects
3. A simulated Chrome-like rect union algorithm (`unionEvenIfEmpty`) vs the raw Range bounding box
4. A side-by-side comparison when toggling RTL and `white-space: pre-wrap`

---
## Minimal Reproduction Logic
The POC constructs ranges like this:
```js
const range = new Range();
range.setStart(spaceTextNode, 0);      // space at end of visual line
range.setEnd(nextTextNode, 0);         // offset 0 of following node
```
Even though the end offset is `0` in the *next* node, the Range still includes all content from the start position through the end of the start text node (i.e., the trailing space). Visually this corresponds to a single line terminal space.

Under RTL + `pre-wrap`, Chromium sometimes generates more than one client rect, inflating or splitting the geometry unexpectedly.

---
## Visual Legend
Inside `index.html` you will see overlays:
- Yellow translucent box(es): Each raw `clientRect` from `Range.getClientRects()`.
- Magenta dotted rectangle: The Chrome-like accumulated union (`unionEvenIfEmpty` emulation).
- Red 1px outlines: Individual inline `<span>` runs inside the paragraphs (showing segmentation of the text flow).

---
## Using the POC
Open `index.html` in different browsers.

Right panel contents:
1. Two paragraphs (first is RTL initially).
2. Controls (checkboxes):
   - `white-space: pre-wrap` – Toggles between `pre-wrap` and `normal`.
   - `RTL` – Adds/removes `direction: rtl` on the first paragraph.
3. Summary panel – Reports whether all measured range bounding heights are equal, plus a per-range breakdown and delta.
4. README section – This explanatory block (inline for quick context).

Actions:
- Toggle the checkboxes and watch console output (press F12 → Console).
- Observe overlay changes (yellow & magenta boxes) vs textual spans (red outlines).

Console logs for each range include:
- Start / end container text
- Bounding rect metrics
- Client rect list
- Chrome-like union result

---
## Interpreting the Summary Panel
The panel displays:
- Overall equality status (green YES / red NO)
- Per-range lines:
  - `bounding=<height>` vs `chromeUnion=<height>`
  - If heights differ: a signed delta `Δ=+X.XXXX` (highlighted red)
  - If identical: marked green

A red discrepancy line indicates potential problematic geometry (inflated union or unexpected multi-rect fragmentation).

---
## unionEvenIfEmpty Emulation
A simplified JS version approximates the internal Chromium behavior:
- Computes min X/Y and max right/bottom across rects
- Adjusts width/height via a `nextUp()` function to mimic floating point expansion safeguards
- Illustrates how final bounding boxes can become larger than an intuitive single line height

Note: This is an approximation; internal engine details (clamping, pixel snapping) may differ.

---
## Potential Root Cause (Hypothesis)
Blink's inline layout + bidi resolution + preserved whitespace at line ends may produce additional line box fragments. When creating a range at a boundary, the engine might include an extra (empty or minimal) rect that inflates the merged bounding height or prevents merging into a single logical line box. I suspect that the merge logic in `LayoutText::AbsoluteQuadsForRange` [(pointer)](https://source.chromium.org/chromium/chromium/src/+/main:third_party/blink/renderer/core/layout/layout_text.cc;l=580;drc=3bf1d9f217305bc024a79c10c0030bef1fb86d7d) is not taking the preserved space into consideration for RTL text.
