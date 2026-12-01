# Reading Handwritten Workorders with Small Local VLMs (paper draft)

Nov 30, 2026 · Jose

## Working abstract

A 7–8B vision-language model running locally reads handwritten warehouse moves off phone photos of printed workorders with 34/36 rows right and no wrong row left unflagged, up from 21/36 when the same model reads the whole page. The gain comes from the pipeline, not model size: the printed rows are rebuilt from the ERP instead of read, each row is aligned to the form's own report layout, every handwritten cell is cropped and asked about separately, red reviewer ink is dropped out, and ditto marks are recognised in code. Ground truth comes from the moves later keyed into the ERP, so no page is labelled by hand.

Status: 4 pages, 36 rows, 3 workorders. Every number here is preliminary until the test set grows.

**Part 2 (Dec 1, 2026).** When the paper is ours to design, a form with corner markers and one box
per character, read with one model call per page, matches that accuracy (18/19 lines, nothing wrong
and silent) at about a third to a half of the time per row. Crews' ditto arrows are kept and found in
code, which took the same photos from 1/19 lines to 18/19.

## Outline

1. **Introduction.** Paper workorders on a warehouse floor; why whole-page VLM reading fails on them; our claim that layout knowledge and code-side rules beat a bigger model.
2. **Related work.** Six threads, below.
3. **Task and data.** The form, what crews write (cooler digit, bin, splits, counts, dittos, red check loops), phone photos with keystone and warm light; the ERP transfer history as ground truth.
4. **Method.**
   1. Page identification by on-device OCR.
   2. Printed rows rebuilt from the ERP, never read.
   3. Per-row alignment from the report layout, anchored on OCR text that matches what was printed.
   4. Per-cell crops with red dropout.
   5. Ditto detection in code.
   6. Rules in code and red/amber/silent review states.
5. **Evaluation.** Scoring against keyed moves; per-field and per-row accuracy; wrong-and-silent as the safety metric; cost in model calls and seconds.
6. **Results and ablations.** Whole page → row strips → cells → red dropout → ditto detection, for two models.
7. **Designing the form for the reader (Part 2).** Corner markers and one homography; comb boxes
   and ink-only empty detection; fields snapped to their printed outlines; one labelled sheet per
   page; ditto arrows found as strokes crossing box gaps; keeping crews' conventions instead of
   replacing them. See `docs/form_redesign.md`.
8. **Future work.** Closed-list re-asking, model agreement as a flag, fine-tuning on harvested cells.
9. **Limitations.** Small test set, one form, one site, one photographer style.
10. **Conclusion.**

## Related work

Most of our design has precedent; ditto detection and ERP-derived ground truth do not appear in what we found. Figures below are the authors' own claims, taken from abstracts and search excerpts; the full papers are still to be read.

| Thread | What others report | How it maps to us |
| --- | --- | --- |
| End-to-end vs staged | [FormLens](https://cvit.iiit.ac.in/images/ConferencePapers/2025/FormLens.pdf) fine-tunes one VLM for whole handwritten forms and reports beating commercial systems. A [multistage KYC pipeline](https://aclanthology.org/2026.acl-industry.99.pdf) reports up to 31.9 points over end-to-end. [CM1](https://arxiv.org/html/2505.04214v1) finds layout as hard as the handwriting. | Our runs side with staging when the form is fixed: whole page 21/36, per-cell crops 34/36. |
| Form registration | Aligning to a blank template by keypoints gave ~99% digit accuracy ([metric learning](https://arxiv.org/pdf/2504.18948)). [Words as geometric features](https://arxiv.org/html/2505.18925v1) aligns from OCR words with RANSAC. A [patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11610084) notes handwriting overflows fixed boxes. | We align per row, not per page, and accept an anchor only when its OCR text equals what the ERP says was printed. Cells span the band between printed lines. |
| Colour dropout | Forms printed in a dropout colour that scanners remove ([ABBYY](https://help.abbyy.com/en-us/flexicapture/12/distributed_administrator/ap_recommended_fone_colors/), [Drop-out ink](https://en.wikipedia.org/wiki/Drop-out_ink), [US7853074](https://patents.google.com/patent/US7853074)). | Inverted: we drop the reviewers' red annotations, not the form, using white balance and the red channel so pencil under a loop survives. |
| Closed vocabularies | Handwriting accuracy rises sharply with a small lexicon, and a reading that lands in the lexicon is rarely wrong ([Buffalo thesis](https://cedar.buffalo.edu/~govind/faisalThesis.pdf), [lexicon verification](https://ar5iv.labs.arxiv.org/html/1612.07528)). | The ERP's warehouse list is our lexicon: checked today (red when absent), next to be used for re-asking. |
| Agreement as confidence | [Consensus Entropy](https://tianyilt.github.io/consensus-entropy/) (CVPR 2026) uses disagreement between VLMs as uncertainty and reports beating self-consistency and VLM-as-judge. [Test-time augmentation](https://ar5iv.labs.arxiv.org/html/2509.09722) votes over altered images. Checks cross-read [figures and words](https://bankersonline.com/qa/courtesy-amount-recognition-car). | Two local models disagreeing on a cell is a free amber flag we don't use yet. |
| Confidence and routing | [ConfBench](https://huggingface.co/papers/2608.01792): VLM confidence is poorly calibrated; OCR text beside the image helps. [EXTRACTCONF](https://arxiv.org/pdf/2606.24420): 99.1% on the 80% auto-accepted vs 73.3% base. | Our red / amber / silent states are a routing rule; wrong-and-silent is the number we drive to zero. |

Gaps we can claim: ditto marks in handwritten tables; ground truth harvested from the system of record instead of labelled; small local models only, gains from the pipeline.

## Results so far

Qwen3-VL 8B on per-cell crops with red dropout and ditto detection gets 34 of 36 rows right, and both misses are flagged red. Each row below adds one change to the row above it; a row is right only when every warehouse and quantity matches the ERP.

| Pipeline | Qwen2.5-VL 7B | Qwen3-VL 8B | Wrong and silent |
| --- | --- | --- | --- |
| Whole page, one call | 21/36 | — | most of the hard page |
| Row strips | 26/36 | — | 3 |
| Row strips + rules in code (cooler digit, quantity cell, page order) | 31/36 | 33/36 | 2 / 1 |
| Cells from the report layout, red dropout | 26/36 | 33/36 | 0 |
| + ditto detection | 28/36 \* | **34/36** | 0 |

\* Hard page re-run only; one Qwen2.5 page was scored before a placement fix. Qwen3's two misses are a handwritten `2` read as `A`, red because the resulting warehouse code does not exist.

Ditto detection alone: 8 of the hard page's 10 ditto blanks found, none of the 62 written blanks mistaken for one. The two misses have a faded red loop crossing the line and are left to the model, which reads them right.

Cost: cells take three model calls per row, about 30–45 s a row on an Apple M4 against about 11 s for strips. Ditto detection skips 8 of the hard page's 36 cell calls.

Open before publishing: the remaining Qwen2.5 cells re-run, a no-red-dropout comparison, and a larger test set.

## Results so far, Part 2: the redesigned form

Same model (Qwen3-VL 8B, local), a new form, a 17-row workorder of 19 lines scored against what is
written on the sheets.

| Pipeline | Calls | Time | Lines right | Wrong and silent |
| --- | --- | --- | --- | --- |
| One call per field | 65 | 611 s | 18/19 | 1 |
| One call per page (labelled sheet) | 7 | 335 s | 18/19 | 0 |
| Ditto arrows sent to the model | 9 | 351 s | 1/19 (32/33 lines red) | 0 |
| Ditto arrows found in code | 6 | 295 s | 18/19 | 0 |

Points for the paper:

- **Call count, not image size, sets the time** for a small local model (roughly 9–18 s fixed per
  call). Batching a page's fields onto one labelled image keeps accuracy and halves the time.
- **Empty-box detection is a geometry problem.** The worst-looking page was almost all read
  correctly; its red flags came from printed outlines counted as ink. Snapping each field to its
  outline separated written (≥ 15 %) from empty (≤ 4.5 %) on every test photo.
- **Some marks can't be read from inside one box.** A ditto arrow is a `1` in every box it crosses.
  Its tell is a stroke through several boxes and the gaps between them; found in code: 27/27, none
  wrong, about 0.1 s a page.
- **Keeping a convention beat replacing it.** The checkbox that replaced dittos was cleaner for the
  reader and unused by the crews.

Related-work angle to check: form design for machine reading (comb fields and dropout inks are
long-standing practice in OMR/ICR and census forms); marker-based page registration (ArUco).

## Future work: fine-tuning

Fine-tuning waits on data, not tools: 36 labelled rows is far too few, but every page the crews keep sending can label itself. The plan is to start harvesting labelled cells now, try the cheap options first, and train weights only if they fall short.

### Where the labels come from

Each approved page yields about three labelled cells per row with no hand labelling:

- **Cell image:** the crop the reader already makes from the layout frame (cooler, bin, quantity), stored with its frame.
- **Label:** the move keyed into the ERP for that pallet (cooler, bin, quantity, splits); the reviewer's edit when they corrected a read; `ditto` when the warehouse equals the row above and the blank was empty or a line.
- **Hard cases:** cells where the model was wrong, flagged amber or red, or edited by a reviewer. These are the ones worth most in training.

To do first: save cell crops and frames at read time (today only the answers are stored), and a job that joins them to keyed moves once a workorder is entered.

### Options, cheapest first

1. **Few-shot prompts.** Put 3–5 labelled example crops (a three-digit bin, a letter-digit bin, a ditto arrow) in the prompt. No training; measures how much examples alone fix.
2. **Closed-list answers.** Ask the model to pick from the ERP warehouses that fit, or score each candidate. Fixes the `2`-read-as-`A` errors without touching weights.
3. **Small specialised recognisers.** A digit classifier for the cooler and a short-string handwriting model for the bin, both tiny and fast, with the VLM as fallback when they disagree or are unsure. Classic closed-vocabulary recognition says this is where accuracy comes cheapest.
4. **LoRA on the VLM.** Low-rank adapters on Qwen2.5-VL 7B or Qwen3-VL 8B, trained on cell crops with their JSON answers, merged and served through Ollama as today. Training could run on the M4 or a rented GPU; which toolchain supports these models end to end is still to verify.

### Rules for a fair test

- Split by workorder and photo date, never by row: rows of one page share light, angle and handwriting.
- Keep the current three workorders as a fixed held-out set, scored by the same `evaluate` command.
- A fine-tuned model ships only if it raises rows right without raising wrong-and-silent.
- Synthetic cells (digits drawn onto blank cell crops, with red loops, blur and warm light) can pad rare cases like splits, but are never in the test set.

Open question: how many workorder pages a season produces, which sets how soon option 3 or 4 has enough data.

## References to read and verify

None of these has been read in full yet; numbers above come from abstracts and search excerpts. Check each citation's ID and venue before it goes in the paper.

- [ ] [Consensus Entropy](https://tianyilt.github.io/consensus-entropy/): agreement between VLMs as an OCR confidence signal.
- [ ] [Beyond Accuracy](https://arxiv.org/pdf/2609.15706): VLMs vs fine-tuned models vs OCR+regex on templated checks.
- [ ] [ConfBench](https://huggingface.co/papers/2608.01792): calibration of VLM confidence in key information extraction.
- [ ] [EXTRACTCONF](https://arxiv.org/pdf/2606.24420): signals for routing extracted fields to review.
- [ ] [Words as Geometric Features](https://arxiv.org/html/2505.18925v1): homography from OCR words.
- [ ] [FormLens](https://cvit.iiit.ac.in/images/ConferencePapers/2025/FormLens.pdf): end-to-end handwritten form digitisation.
- [ ] [CM1](https://arxiv.org/html/2505.04214v1): handwritten key-value extraction benchmark.
- [ ] [Multistage KYC pipeline](https://aclanthology.org/2026.acl-industry.99.pdf): staged vs end-to-end extraction.
- [ ] [Test-time augmentation for historical records](https://ar5iv.labs.arxiv.org/html/2509.09722).
- [ ] [Lexicon verification for handwriting](https://ar5iv.labs.arxiv.org/html/1612.07528) and the [Buffalo thesis](https://cedar.buffalo.edu/~govind/faisalThesis.pdf) on lexicon size.
- [ ] Colour dropout background: [ABBYY](https://help.abbyy.com/en-us/flexicapture/12/distributed_administrator/ap_recommended_fone_colors/), [Drop-out ink](https://en.wikipedia.org/wiki/Drop-out_ink), [US7853074](https://patents.google.com/patent/US7853074).
