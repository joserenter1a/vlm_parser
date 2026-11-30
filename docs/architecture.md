# Architecture

The system is three cooperating parts: an **ingest worker** on a local server, a **desktop review
app**, and an **evaluation harness**. They share an app database. The ERP is the system of record
and is only ever read.

```mermaid
flowchart TB
    subgraph Floor
        P[Crew photographs<br/>the annotated page]
    end
    subgraph Worker["Ingest worker (local server)"]
        W1[Stage 1: convert<br/>HEIC/PDF to JPEG ≤ 2000 px]
        W2[Stage 2: identify<br/>on-device OCR of the printed header]
        W3[Stage 3: read<br/>per row, per cell]
        W1 --> W2 --> W3
    end
    subgraph Desk["Desktop review app (MVC)"]
        R1[Photo + lines side by side]
        R2[Edit a cell]
        R3[Re-verify warehouses<br/>against the ERP, no model]
        R4[Approve]
        R1 --> R2 --> R3 --> R4
    end
    subgraph Eval["Evaluation harness"]
        E1[Re-read pages with<br/>the current code + a model]
        E2[Score vs moves<br/>keyed into the ERP]
        E1 --> E2
    end
    VLM[[Local VLM server<br/>loopback only]]
    ERP[(ERP<br/>read-only)]
    DB[(App database)]

    P -->|drop folder| W1
    W3 <--> VLM
    W2 -. workorder exists? .-> ERP
    W3 -. printed rows, warehouses .-> ERP
    W1 & W2 & W3 --> DB
    DB --> R1
    R2 & R3 --> DB
    R3 -.-> ERP
    E1 <--> VLM
    E1 -. read only .-> DB
    E2 -. keyed moves .-> ERP
```

## Stage 1–2: convert and identify

Photos land in a shared folder: HEIC, JPEG or PDF, any orientation. The worker:

1. converts each to a JPEG of at most 2000 px on the long side;
2. runs on-device OCR (Apple Vision) and stores every token with its box;
3. finds the workorder number, page number and print timestamp in the printed header and footer, and
   checks the workorder exists in the ERP.

Cover pages, duplicates, unreadable headers and photos dropped in the wrong folder are flagged in the
list rather than failing silently.

## Stage 3: read a page

```mermaid
sequenceDiagram
    participant W as Worker
    participant ERP as ERP (read-only)
    participant G as Geometry
    participant M as Local VLM
    W->>ERP: print stamps for this workorder before the print time
    ERP-->>W: printed rows (pallet, part, qty) in report order
    W->>G: align printed rows to OCR'd part IDs
    G-->>W: rows on this page + a frame per row
    loop each row
        W->>G: crop cooler, bin, qty cells (red dropout)
        G-->>W: 3 crops + ditto check for cooler and bin
        alt blank is a ditto
            W->>W: take the row above's value (amber)
        else
            W->>M: cell crop + JSON schema
            M-->>W: {coolers: [...]}, {destinations: [...]}, {numbers: [...]}
        end
        W->>W: rules in code → lines, problems (red), notices (amber)
    end
```

### Which printed rows are on this page

The printed rows come from the ERP, not the photo. They are rebuilt from the scanner stamps that
placed each pallet on this workorder before the page was printed. They come out in the order the
legacy report sorts them, which matches the paper exactly on every test page.

Rows are matched to the OCR'd part IDs with a sequence alignment, so rows keep their order. Matching
uses a fuzzy similarity because neighbouring part IDs differ by a digit or two and OCR misreads one or
two. When the same part appears on several pallets, the pallet number printed above it breaks the
tie. That keeps a page-2 row from matching a page-1 pallet with the same part.

### The geometry of a row

The legacy report definition fixes every field's position in report units (1/10,000 inch). A row's
**frame** maps report units (u across, v down from the row's top) to photo pixels:

```
x = tx + u·ex − v·ey
y = ty + u·ey + v·ex
```

This is a rotation, a scale and a shift: four unknowns, so two anchor points fix it.

```
  report units ─────────────────────────────────────────────────────────▶ u
  │  [PART-ID........]  description ...........        [ QTY]  [cooler]  [ bin   ]
  │  ▲ left edge (anchor A)                       right edge ▲          ______    _________
  ▼                                               (anchor B)          writing sits ON the blanks
  v
```

- **Anchor A** is the part ID's left edge. It is a left-aligned field, and the part ID is the
  cleanest OCR on the page.
- **Anchor B** is the printed quantity's right edge (a right-aligned field). It is accepted only when
  its OCR text exactly equals the quantity the ERP says was printed. A handwritten number near it is
  never mistaken for print.
- **Pass 1:** rows with both anchors and no ambiguity get a solved frame.
- **Pass 2:** rows whose quantity token was ambiguous take the candidate closest to where pass 1
  predicts it.
- **The rest:** rows with no usable quantity anchor take their rotation and scale interpolated by row
  index between solved rows, placed at their own part ID.

Each row gets its own frame because a phone photo's keystone changes the scale and rotation from top
to bottom. On one test page the part-ID column leans the opposite way to the rows, so a single
page-level transform, or one fitted to the column, puts crops in the wrong place.

The row pitch must include a group footer the report prints after every row. Missing it shifted every
crop below the first.

### Cells, red dropout and dittos

Each row's cooler, bin and quantity cells are cut out of the photo and straightened through the
frame. A cell spans the band from just under the previous row's printed line to just below its own.
The writing sits *on* the printed blank, so a stacked two-line split fits inside it.

**Red dropout.** Each crop goes through three steps:

1. **White balance:** scale each channel so the paper comes out neutral. The paper colour is the
   median of the brighter half of the pixels.
2. **Grey from the red channel:** red ink is nearly as bright as paper in that channel, while pencil
   and blue or black pen stay dark. A digit under a red loop therefore survives.
3. **Paint out leftover red:** pixels that are still clearly red and bright become paper.

**Ditto detection** runs on the cooler and bin blanks:

1. Find the printed blank as the fullest pixel row near where the layout puts it.
2. If nothing is written above it, the cell is a ditto: **blank**.
3. Otherwise, look for a single narrow stroke where the digit body starts. Follow it **up** through a
   gap band that this row's digits never reach. It must be there in ≥ 70% of the gap's rows.
4. Follow it **down** to the blank. It must run alone, except for arrowhead arms that close in on it
   going down.
5. If all of that holds, the cell is a ditto: **line**. Anything else is "unsure", and the model reads
   the cell.

### Rules in code

| Rule                                                                 | Why                                                       |
| -------------------------------------------------------------------- | --------------------------------------------------------- |
| A cooler is one digit; anything longer was the bin, read one blank left. | On ditto rows models shift the bin into the cooler field. |
| A blank cooler or bin takes the row above's, shown amber.            | Lines and arrows mean "same as above".                    |
| A second number in the quantity cell, 50–150% of the printed one, is the count (amber). Numbers equal to a neighbouring row's quantity are ignored. | Asking "is it circled?" was always answered yes; listing numbers works. A crop can catch a neighbour's digits. |
| Splits must add up to the count, or to the printed quantity.         | Catches a missed or invented split.                       |
| Every warehouse must match the code shape and exist in the ERP (red).| Catches garbage. It can't catch a wrong but real bin.     |

## Review app

The review app is a PyQt6 desktop app built model–view–controller. All SQL lives in `.sql` files, and
database access is async so the UI never blocks.

- The photo and the lines sit side by side, coloured red, amber or clean, with the reasons in a
  tooltip.
- The reviewer can edit cooler, bin, count and split quantities. Edits are validated in the data
  layer, not only the UI.
- **Verify** re-pulls the ERP's warehouse list and re-runs every rule in code. No model is involved,
  so a reviewer's fix is checked in milliseconds.
- Every edit is saved with one audit row per changed column, in the same transaction.
- "Read again" warns when it would discard a reviewer's edits.

## Data model (simplified)

```mermaid
erDiagram
    PHOTO ||--o{ READING : "one per model"
    READING ||--o{ READ_LINE : has
    READING ||--o{ LINE_EDIT : "audit"
    PHOTO {
        uuid photo_id
        bytes jpeg
        json ocr_tokens
        string workorder
        int page_no
        timestamp printed_at
        string stage
    }
    READING {
        uuid reading_id
        string model_key
        string status
        json raw_answers
    }
    READ_LINE {
        uuid line_id
        int row_no
        int split_no
        string pallet
        string part
        string cooler
        string bin
        int counted_qty
        int qty
        string problems
        string notices
    }
    LINE_EDIT {
        uuid edit_id
        int row_no
        string column_name
        string old_value
        string new_value
        string edited_by
        timestamp edited_at
    }
```

## Operational notes

- The VLM server listens on loopback only, and model weights live on local disk. No photo or crop
  leaves the building.
- Model calls go through one injected `ask(image, prompt, schema)` function. The reader is
  unit-tested with a fake `ask`, with no model and no database. All geometry, dropout, ditto,
  alignment and scoring code is tested this way.
- If the worker is stopped, it re-queues half-finished readings when it starts again. One page
  failing never stops the loop.
