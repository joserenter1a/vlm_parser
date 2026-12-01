# Part 2: redesigning the form for the reader

Part 1 read the legacy printout as it was. Every gain came from the pipeline: OCR anchors, a frame
per row, cell crops, red dropout, ditto detection. The best result was 34/36 rows, at 30–45 s per
row, because each row still needed three model calls and the geometry had to be rebuilt from the
photo.

Part 2 asks the other question: **if we control the paper, what should the paper look like for a
small model to read it?** The constraint was the crews. The form had to stay one they would fill
in, including habits like drawing a ditto arrow down the column, which they asked to keep.

> As in the rest of this repo, every workorder, warehouse code and example is invented. The
> measurements are real, from test sheets printed on the new form and filled in by hand.

## Results first

| Version, same 17-row workorder | Model calls | Time | Lines right | Wrong and silent |
| --- | --- | --- | --- | --- |
| v2 form, one call per field | 65 | 611 s | 18/19 | 1 |
| v2 form, one call per page (fields on a sheet) | **7** | **335 s** | 18/19 | **0** |
| v3 form (ditto arrows), arrows sent to the model | 9 | 351 s | 1/19 | 0, but 32 of 33 lines red |
| v3 form, arrows found in code | **6** | **295 s** | **18/19** | **0** |

Qwen3-VL 8B, Ollama on an Apple M4, warm model unless noted. "Lines" counts each destination of a
split separately (17 printed rows, 19 lines). Times include one model load per run.

Against Part 1's best pipeline on the legacy form (30–45 s per row), the new form reads at about
10–20 s per row, with no OCR geometry and no per-row model calls. The pages and the test set differ
from Part 1, so the accuracy figures are not a like-for-like comparison. Both are small samples.

## What changed on the paper

```
 ┌■┐                                                       ┌──QR──┐                ┌■┐
 └─┘  Storage workorder #W1234   page 1 of 2               └──────┘                └─┘
      PALLET  VARIETY / part ID         GRADE    QTY │ TO  │ TO BIN │ QTY MOVED │ OK
      P0001   Maple, Red Sunset          6 FT    120 │ [3] │[B][1][2]│[ ][ ][ ][ ]│ [ ]
              X0000000001                    2nd bin │ [ ] │[ ][ ][ ]│[ ][ ][ ][ ]│
      ...
 ┌■┐                                                                               ┌■┐
 └─┘                                                                               └─┘
```

| Feature | Why it helps the reader |
| --- | --- |
| **ArUco markers** in the four corners | Four known points give one homography for the whole page. No OCR anchors, no frame per row. |
| **A QR code** with form version, workorder, page n of N and print time | The page identifies itself. The version stops a photo of an old layout being read with new box positions. |
| **One box per character** ("comb" fields, as on census and tax forms) | A box holds one character of a known kind: a digit, or letter-or-digit for a bin's first place. Empty or not is decided by counting ink, without a model. |
| **A second destination line** under every row | A split pallet is two filled lines, not two stacked notes squeezed into one blank. |
| **Grid in a dropout colour** (light red; grey for black-and-white printers) | The red-channel greyscale from Part 1 removes the grid, leaving only pencil. |
| **Field-first text** | The crews go by the variety name and the grade as they say it (`6 FT`, `1" BR`), so those print large. The part ID prints small. Not a reader feature, but it is why the form gets filled in. |

### What we took out again

Two features of the first draft were removed at the crews' request. Both removals made the reader
simpler, not harder:

- **A "same as above" checkbox.** It replaced the ditto marks crews already use. They kept drawing
  arrows anyway, so the reader learned to find arrows (below) and the checkbox went.
- **A "count if different" box.** A quantity moved that differs from the printed quantity *is* the
  count. One field fewer to read and one fewer rule to explain.

## What changed in the reader

```mermaid
flowchart LR
    A[Photo] --> B[Find 4 corner markers<br/>numpy + Pillow]
    B --> C[One homography<br/>rectify to 4 px/pt]
    C --> D[Snap each field<br/>to its printed outline]
    D --> E[Ink per box<br/>empty? ticked?]
    D --> F[Ditto strokes<br/>found in code]
    E --> G[Filled fields only]
    F --> G
    G --> H[Labelled sheet:<br/>all fields of a page<br/>in one image]
    H --> I[Local VLM<br/>one call per sheet]
    I --> J[Rules in code<br/>red / amber / clean]
```

### 1. Markers without OpenCV

The corner markers are standard 4×4 ArUco patterns, but the reader finds them with NumPy and
Pillow only: threshold against a local background estimate, take 4-connected components in each
corner of a downsampled mask, keep square blobs of the right fill, then sample each candidate's 6×6
cells through its corners and check the ID. On the test photos all four markers are found in about
0.04 s with a corner error of at most 3 px. A direct linear transform gives the page homography, and
the page is resampled straight-on at 4 pixels per point.

### 2. Ink decides what the model sees

For each box: the share of its inside that is darker than 80 % of *that box's own* paper
brightness. A written box holds at least 15 % ink, an empty or erased one at most 4.5 %, measured
across three test photos. A ticked checkbox holds at least 8 %, an empty one 0 %.

Getting there took two fixes, both found by a page full of red flags:

- **Snap each field to its printed outline.** Paper is never flat, so a field can sit up to about
  10 px (2.5 pt) from where the homography puts it. The outline then counts as ink, and empty boxes
  read 4–15 %. The reader now searches small shifts for the one that puts the most dark under the
  field's top, bottom and box edges, using row and column darkness profiles, so it costs almost
  nothing. With a red dropout grid there is no outline to snap to and nothing to mistake for ink.
- **Measure against the box's own paper.** A shadow or a darker patch of the sheet made a whole box
  look faintly inked.

Before these fixes the model was asked about empty boxes, and it filled them in: invented second
bins turned single moves into splits that didn't add up.

### 3. One call per page

Each model call on this hardware has a fixed cost of roughly 9–18 s, whatever the image size. A box
layout invites one call per field, which turned out to be the slow path: 65 calls for 17 rows.

Instead, every filled field on the page is cropped, scaled to the same height and stacked on one
image, labelled `F1`, `F2`, … in the margin. The prompt lists each label with its box count and
what each box may hold, and the schema asks for `{label, boxes: [...]}` per field. Up to 12 fields go
on a sheet. Bins are read twice, once stretched to full contrast and once plain, and a disagreement
is flagged amber. That second look is what catches a crossed 7 read as a 4.

Same accuracy as one call per field (18/19 lines), in 7 calls instead of 65, at about half the
time. The one miss per-page made was flagged amber ("read as 418 or 448: check it"). The one miss
per-field made was not flagged at all.

### 4. Ditto arrows found in code

Crews mark "same as above" by drawing a line down the column, often ending in an arrowhead, across
several rows. Sent to the model one box at a time, each piece of the line is a `1` and the
arrowhead is a `2` or a `7`. The line also crosses the empty second-destination boxes, so every row
looked like a split with no quantities: **32 of 33 lines red, 1 of 19 right.** Telling the model in
the prompt that ditto marks aren't characters did not help, because from inside one box it cannot
tell.

The shape that gives it away is one stroke running through several boxes *and the gaps between
them*. No handwritten digit leaves its box. So before any model call:

1. Each box column is searched on its own, with every box's printed sides blanked out where the
   snapping found them (otherwise outlines joined through the grey row shading look like a stroke).
2. Connected dark strokes at least 24 pt tall are candidates.
3. A field is a ditto if the stroke **passes through it as a thin line** (median width at most
   5 pt), coming in at its top, or starting in a box that holds no other ink. It is also a ditto if
   the stroke **comes in at its top and ends inside it**: that box holds the arrowhead.
4. The box the stroke *starts from* usually holds the value being copied, such as a `3` with the
   line drawn down from it. There the stroke starts below the digit, or is joined to something wider
   than a line, so it is read as usual.

Ditto fields are never sent to the model. They take the row above's value, flagged amber. On the two
test pages the check marked 27 boxes as dittos, all correct, kept all 3 digits that arrows started
from, and took about 0.1 s a page. A written `1` stays inside its box and is not mistaken for one.
With it, the same photos read 18/19 lines with no red flags.

## Lessons

- **Design the input, not just the pipeline.** A few hours of form design removed whole stages of
  Part 1: OCR anchors, per-row frames and the alignment of printed rows to the photo.
- **Keep people's conventions and make the code handle them.** The checkbox was the cleaner design
  for the reader. The arrow is what people draw. Finding arrows in code took an afternoon; changing
  a crew's habits would have taken a season.
- **Batch to beat fixed costs.** For a small local model, the number of calls matters more than the
  size of each image. One labelled sheet per page beat one call per box on time, with no loss of
  accuracy.
- **Most "reading errors" weren't.** On the page that looked worst, the model had read almost every
  written character right. The red came from deciding which boxes were filled, and from strokes no
  model could interpret from inside one box. Both were fixed in code, in milliseconds.
- **Every version has a version number.** The QR and footer name the layout, and the reader refuses
  a photo of a retired layout instead of reading boxes that have moved.

## Also in this round

- **Reading starts on its own.** As soon as a new photo is identified as a page of a known
  workorder, the worker queues it for reading. People only press Read Again for re-reads, and that
  button is limited to the developers.
- **Fully local.** The cloud model used as a control group in Part 1 was removed from the code
  entirely. Every photo stays on site.

## Limits

- Two workorders, three photos, one writer, one phone. The thresholds (ink levels, stroke length and
  width) were set on these photos and need re-checking as real crews use the form.
- Ditto arrows have been tested in the cooler column only. Bin-column arrows use the same code but
  haven't been seen on paper yet. A slanted arrow that leaves its column, or one drawn exactly on a
  box edge, may be missed. A miss is not silent: the stroke goes to the model and usually turns the
  line red.
- A ditto on a page's first row has nothing above it on that page and is flagged red.
