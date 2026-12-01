# Design decisions and trade-offs

Each decision records the context, what was chosen, what else was considered, and what it costs.

---

## 1. Small local models, not a cloud API

**Context.** The photos show the company's stock and operations. A larger hosted model was tried
early as a control.

**Decision.** Use only open 7–8B VLMs served on a local machine (Ollama on an Apple M4, loopback
only). Cloud providers were removed from the model picker.

**Trade-offs.**

- **For:** no data leaves the building, no per-call cost and no external dependency.
- **Against:** weaker models, and slow ones: 30–45 s per row with per-cell reading.
- **Consequence:** every accuracy gain had to come from the pipeline, which is the point of the
  work.

## 2. Never ask the model for what the system already knows

**Context.** The pallet, part and quantity on each row are printed. They are also recorded in the
ERP's scan history.

**Decision.** Rebuild the printed rows from the ERP and give the model only handwriting to read.

**Alternatives.** Have the VLM transcribe the whole row. It misreads 12-character part IDs and
invents rows.

**Trade-offs.**

- **For:** printed fields are exact.
- **Against:** this depends on the ERP's stamp history being complete. The rebuild had to be checked
  against every test page; it matched all of them exactly.

## 3. A per-row frame from the report layout

**Context.** Phone photos are keystoned. Crops placed by guesswork cut digits in half or catch the
neighbouring row.

**Decision.** Use the legacy report definition's field positions. Solve a similarity transform per
row from two printed anchors found by OCR, and accept an anchor only if its text equals what the ERP
says was printed.

**Alternatives considered.**

| Option                                     | Why not                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| One homography per page (keypoint or OCR-word registration) | Phone pages are not flat; the scale and rotation drift row by row.                 |
| Anchor on the description column           | Red loops hide it; handwriting near it was picked up as an anchor.                                |
| Rotation from the part-ID column's slope   | Keystone shears the column: on one page it leans opposite to the rows.                            |
| Let the VLM find the cells                 | Slow, and wrong on exactly the messy pages that matter.                                           |

**Trade-offs.**

- **Against:** each form type needs its layout described. A second form type is not supported yet
  because the meaning of its columns is unconfirmed.
- **For:** the layout is fixed by the legacy report and costs nothing to read.

## 4. One crop per cell, not a row strip

**Decision.** Use three crops and three questions per row (cooler, bin, quantity), each with a JSON
schema.

**Trade-offs.**

- **For:** the stronger model went from 33 to 34 of 36 rows, and from one silent error to none. It
  read a stacked split correctly for the first time.
- **Against:** about three times the model calls, so roughly 30–45 s per row against about 11 s.
  This is acceptable for a page reviewed hours later.
- **Caveat:** the weaker model lost accuracy on cells (it invents bins on empty cells). Cell reading
  is only worth it with the stronger model.

## 5. Red dropout from the red channel, not a hue mask

**Context.** The person checking the work draws red loops and lines across the digits.

**Decisions tried, in order.**

1. **Hue/saturation mask, red painted out.** It missed faded loops under warm light, and painting
   erased pencil wherever a loop crossed it.
2. **White balance + grey from the red channel** (chosen). Red ink is nearly paper-bright in that
   channel, while pencil and pen stay dark even under the loop.

**Trade-offs.**

- **Against:** blue ink stays and green ink would partly drop. Very faint loops lose their colour at
  2000 px. Filtering the full-resolution original at ingest is the likely fix.
- **Considered:** requiring a scanner app on the phones for consistent angle and colour. It helps
  geometry, but the software dropout already covers colour, and enforcing an app costs crews' time.

## 6. Ditto detection in code, tuned to abstain

**Context.** On ditto cells, models read the row above's digits poking into the crop, or invent a
bin.

**Decision.** Run an image-analysis check before the model call. It answers "blank", "line" or
"unsure"; only "unsure" goes to the model.

**Trade-offs.**

- **Precision over recall.** A false ditto silently copies the wrong bin, while a missed ditto only
  costs a model call. The result: 8 of 10 dittos found, 0 false out of 62 written blanks. The two
  misses have a faded loop crossing the line, and the model reads those right.
- **Calibration.** It was tuned on a small set. The thresholds are in report units, not pixels, so
  they carry across photo resolutions, but they need re-checking as data grows.

## 7. Rules in code, not in the prompt

**Decision.** Prompts stay short and literal ("list every number you see"). Interpretation happens
in code:

- one-digit coolers;
- the ditto rule;
- deciding which number is a count;
- split sums;
- whether a warehouse exists.

**Why.** Rules in prompts were ignored inconsistently. Asking "is the printed number circled?" got
"yes" every time. Code is testable, deterministic and explains itself in the review tooltip.

## 8. Three review states; optimise the silent error

**Decision.** Every line is red (a rule failed), amber (inferred: ditto, count, split) or clean. The
headline metric is **wrong and clean**, not raw accuracy. Nothing is written to the ERP without a
person approving it.

**Trade-offs.**

- **For:** this keeps the human in control and makes the tool safe to deploy before it is accurate.
- **Against:** amber is noisy on ditto-heavy pages, so reviewers still look at many correct lines.

## 9. Reviewer edits re-verified without a model

**Decision.** Editing a cell re-runs only the rules, against a fresh pull of the ERP's warehouse
list. Every edit is audited with one row per changed column, in the same transaction.

**Why.** A reviewer fixing a bin wants an answer in milliseconds, not another 30 s model call. The
audit trail is also future training data: these are the hard cases with human labels.

## 10. Ground truth from the system of record

**Decision.** Score readings against the transfers later keyed into the ERP for that workorder.
There is no hand labelling.

**Trade-offs.**

- **For:** free and growing labels, and an evaluation that runs read-only against both databases.
- **Against:** labels only exist after the office keys the order, so there is a lag. Keying errors
  would count as model errors. Rows never keyed are reported separately, not scored.

## 11. Measure every change before it ships

**Decision.** An evaluation command re-reads stored pages with the current code and any model,
without writing anything. It prints right / wrong-red / wrong-amber / wrong-silent per row and saves
results after every page, so a stopped run keeps what it read.

**Why.** Several "obvious" improvements made things worse: the hue mask, the description anchor,
cell reading on the weaker model. Without the harness they would have shipped.

---

## 12. Redesign the form instead of only the pipeline

**Context.** Part 1 read the legacy printout as it was. Every row needed OCR anchors, its own frame
and three model calls.

**Decision.** Generate a new form: four ArUco corner markers, a QR code with form version, workorder
and page, one box per character, a second destination line per row, and the grid in a dropout
colour.

**Trade-offs.**

- **For:** one homography per page replaces the per-row geometry. Ink alone decides which boxes are
  empty. A split is two filled lines, not two notes in one blank.
- **Against:** crews must use the new printout, and every layout change needs a version number.
  The reader refuses photos of retired layouts rather than reading boxes that have moved.

## 13. Find the markers without OpenCV

**Decision.** A NumPy + Pillow marker finder (local threshold, connected components, a 6×6 cell
check), plus a direct linear transform for the homography.

**Why.** Adding a computer-vision dependency to a shared desktop suite was not approved. Four markers
of a known dictionary in known corners is a small enough problem: about 0.04 s a page, corners within
3 px.

## 14. One model call per page, not per field

**Context.** On this hardware each call costs a roughly fixed 9–18 s, whatever the image size.

**Decision.** Stack all of a page's filled fields on one labelled image (`F1`, `F2`, …), up to 12
per sheet, and ask for every field in one JSON answer. Bins get a second, plain-contrast sheet, and
a disagreement between the two reads is flagged amber.

**Trade-offs.**

- **For:** 7 calls instead of 65 on a 17-row workorder, about half the time, same lines right. Its one
  miss was flagged; the per-field miss was silent.
- **Against:** one bad answer can shift labels. The labels are printed on the image and checked by
  name in the answer, which keeps that contained. Kept as a switch so either mode can be compared.

## 15. Keep the crews' ditto arrows; find them in code

**Context.** The first redesign replaced ditto marks with a "same as above" checkbox. Crews kept
drawing arrows down the column, and the model read the line as `1`s and the arrowhead as a `2` or
`7`: 32 of 33 lines red.

**Decision.** Drop the checkbox. Before any model call, look for strokes at least 24 pt tall in each
box column, with the printed box sides blanked out. A field is a ditto when such a stroke passes
through it as a thin line, or comes in at its top and ends in it (the arrowhead). The box an arrow
starts from keeps its digit.

**Trade-offs.**

- **For:** 18/19 lines and no red on the same photos; 27/27 ditto boxes found, none wrong; about 0.1 s
  a page; no change to how anyone fills in the form.
- **Against:** tuned on two pages. A slanted arrow that leaves the column, or one drawn on a box
  edge, may be missed. A miss goes to the model, which usually turns the line red rather than wrong
  and silent.

## 16. Snap each field to its printed outline

**Context.** Paper is not flat. A field can sit about 10 px from where the page homography puts it,
so its outline counts as ink and empty boxes look filled.

**Decision.** For each field, search shifts of up to 14 px for the one with the most dark under the
field's edges, using row and column darkness profiles, and measure ink against the box's own paper.

**Why.** Empty boxes sent to the model come back filled: invented second bins turned single moves
into splits. After the fix, written boxes measure at least 15 % ink and empty ones at most 4.5 %.

## 17. Fewer fields where the meaning allows

**Decision.** No separate count box. A single quantity moved that differs from the printed quantity
is the count (amber); blank moves the printed quantity; a split must still add up.

**Why.** It is one box fewer to read and one rule fewer to explain, and it matches how the crews
already think about it.

