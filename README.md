# vlm_parser: reading handwritten workorders with small local VLMs

A production pipeline that turns phone photos of printed, hand-annotated warehouse workorders into
structured stock moves. It runs entirely on local hardware, using 7–8B open vision-language models
(VLMs). On the hardest test page it beats reading the whole page with the same model by a wide margin.

> This repository documents the design and results of work I built for an employer. It contains no
> source code, data, photos, identifiers or credentials from that system. All workorder numbers,
> warehouse codes and examples below are invented, but the measurements are real.

## The problem

A cold-storage warehouse prints a workorder for each storage job. The printed page lists every
pallet to move: pallet, part and quantity. Crews write on it where each pallet went:

- a **cooler** digit and a **bin** code on printed blanks;
- a corrected **count** beside the printed quantity;
- a **split** when one pallet goes to two places (`B4 → 30` over `615 → 150`);
- a **ditto** (a vertical line or arrow, or nothing) meaning "same as the row above";
- red check loops and strike-throughs drawn across everything by the person checking the work.

Office staff then key every move into the ERP by hand. The goal is to read the photo, propose the
moves, and let a person review and approve them rather than type them.

Phone photos are keystoned, warmly lit and shot at an angle. The handwriting is pencil or pen, and red ink crosses the
digits. A VLM given the whole page got **21 of 36 rows** right.

## Results

| Pipeline (cumulative)                               | Qwen2.5-VL 7B | Qwen3-VL 8B | Wrong *and* unflagged |
| --------------------------------------------------- | ------------- | ----------- | --------------------- |
| Whole page, one call                                | 21/36         | n/a         | many                  |
| Row strips                                          | 26/36         | n/a         | 3                     |
| + rules in code                                     | 31/36         | 33/36       | 2 / 1                 |
| Per-cell crops from the report layout + red dropout | 26/36         | 33/36       | 0                     |
| + ditto detection in code                           | 28/36\*       | **34/36**   | **0**                 |

\* hardest page re-run only. The test set is 3 workorders, 4 pages and 36 rows, scored against the
moves later keyed into the ERP (see [evaluation](docs/evaluation.md)). The sample is small, so these
are early numbers.

The number that matters most is the last column: a wrong read that nothing flags. In the final
pipeline every wrong row is flagged red or amber for the reviewer.

## Architecture

```mermaid
flowchart LR
    subgraph Capture
        A[Phone photo] --> B[Shared drop folder]
    end
    subgraph Server["Ingest worker (local server)"]
        B --> C[Convert to JPEG<br/>on-device OCR]
        C --> D[Identify workorder<br/>+ page from print]
        D --> E[Rebuild printed rows<br/>from ERP history]
        E --> F[Align rows to OCR<br/>per-row frame from<br/>report layout]
        F --> G[Crop cells<br/>red dropout]
        G --> H{Ditto?<br/>code check}
        H -- yes --> J[Rules in code]
        H -- no --> I[Local VLM<br/>JSON schema answer]
        I --> J
    end
    subgraph Review["Desktop review app"]
        J --> K[Lines: red / amber / clean]
        K --> L[Reviewer edits<br/>re-verify vs ERP, no LLM]
        L --> M[Approve]
    end
    ERP[(ERP<br/>read-only)] -.-> E
    ERP -.-> L
    APPDB[(App database<br/>photos, readings,<br/>audit log)] <-.-> C
    APPDB <-.-> L
```

More detail is in [docs/architecture.md](docs/architecture.md).

## Key ideas

1. **Don't ask the model what you already know.** The printed rows (pallet, part, quantity) are
   rebuilt from the ERP's own history of what was printed on that workorder. The model is only
   asked about handwriting.
2. **Use the form's own layout.** The legacy report definition fixes where every field prints.
   Each row gets its own similarity transform, solved from two printed anchors found by OCR. An
   anchor counts only if its OCR text equals what the ERP says was printed, so handwriting can't
   pose as print. A per-row frame absorbs the keystone of a phone photo.
3. **Small questions on small crops.** The model gets one crop per cell (cooler, bin, quantity) and a
   JSON schema to fill, not a page and an open question.
4. **Red dropout in software.** Crops are white-balanced to the paper and then converted to grey from
   the red channel. Red check loops vanish, while pencil, pen and pencil *under* a red loop all stay.
   This is the classic scanner "dropout colour" idea run the other way: it removes the reviewers'
   ink, not the form.
5. **Ditto detection in code.** A blank holding nothing, or one stroke coming down from the row
   above, is recognised by image analysis and never sent to the model. Models tend to read the row
   above's digits into it. The check is tuned to say "unsure" rather than guess: 8 of 10 dittos found,
   0 of 62 written blanks mistaken for one.
6. **Rules in code, not in prompts.** These are enforced in code:
   - a cooler is one digit;
   - a blank takes the row above's value;
   - a second number in the quantity cell is a count within 50–150% of the printed one;
   - splits must add up;
   - every warehouse must exist in the ERP.
7. **Optimise for the reviewer.** Every line is red (a problem), amber (inferred, worth a look) or
   clean. The metric driven to zero is *wrong and clean*. Nothing reaches the ERP without a person
   approving it.

The reasoning and trade-offs behind each of these are in [docs/decisions.md](docs/decisions.md).

## Stack

- Python 3.13
- PyQt6 desktop review app, with qasync for asynchronous I/O
- SQLAlchemy over Postgres (app data) and SQL Server (ERP, read-only)
- Apple Vision for on-device OCR
- Ollama serving Qwen2.5-VL 7B and Qwen3-VL 8B on an Apple M4, loopback only
- NumPy and Pillow for geometry and image processing
- pytest for tests, ruff for linting

## In this repo

| File                                         | What it is                                                     |
| -------------------------------------------- | -------------------------------------------------------------- |
| [docs/architecture.md](docs/architecture.md) | Components, data flow, the geometry of a row, the data model   |
| [docs/decisions.md](docs/decisions.md)       | Design decisions with the alternatives and trade-offs          |
| [docs/evaluation.md](docs/evaluation.md)     | How readings are scored without hand labels; ablations         |
| [paper_draft.md](paper_draft.md)             | Working draft of a paper on the approach, with related work    |

## Status and next steps

- **Next:** re-ask the model with the ERP's warehouse list as a closed set. Both remaining Qwen3
  errors are a `2` read as `A`, which produces a warehouse that doesn't exist.
- **Next:** use two models disagreeing on a cell as an amber flag.
- **Later:** harvest labelled cell crops from approved pages for few-shot prompting, small dedicated
  recognisers, or LoRA fine-tuning (see the paper draft).
