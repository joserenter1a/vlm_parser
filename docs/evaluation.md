# Evaluation

## Ground truth without labelling

Every workorder is eventually keyed into the ERP as transfer transactions tagged with the workorder
number. For each printed row, the **keyed moves** are that pallet's transfers within a window after
the print time:

- the warehouse;
- the quantity moved, which is stock before minus stock after.

A row is scored only if it was keyed. Rows never keyed are listed but not counted.

## What is scored

Per printed row:

| Field  | Right when                                                                    |
| ------ | ----------------------------------------------------------------------------- |
| cooler | Every destination's cooler matches.                                           |
| bin    | Every destination's bin matches.                                              |
| qty    | Every destination's quantity matches (count corrections included).            |
| row    | All destinations match as a set, in any order, so splits are scored whole.    |

Wrong rows are split by what the reviewer would see:

- **red**: a rule failed, e.g. the warehouse doesn't exist;
- **amber**: a notice was raised (ditto, count, split), so the reviewer is asked to look;
- **silent**: nothing flags it. This is the number driven to zero.

## Test set

3 workorders, 4 pages and 36 rows, from real crews. One page is deliberately hard:

- dim, warm light;
- heavy keystone;
- 10 ditto blanks;
- faded red loops across half the rows.

This is small. The results are early numbers to steer development, not a benchmark.

## Ablations

| Pipeline (cumulative)                               | Qwen2.5-VL 7B | Qwen3-VL 8B | Silent wrong |
| --------------------------------------------------- | ------------- | ----------- | ------------ |
| Whole page, one call                                | 21/36         | n/a         | many         |
| Row strips                                          | 26/36         | n/a         | 3            |
| + rules in code (cooler digit, qty cell, page order)| 31/36         | 33/36       | 2 / 1        |
| Cells from the layout + red dropout                 | 26/36         | 33/36       | 0            |
| + ditto detection                                   | 28/36\*       | **34/36**   | 0            |

\* hard page re-run only.

On the hard page alone (12 rows), ditto detection took Qwen3-VL 8B from 9/12 to 10/12 and Qwen2.5-VL
7B from 6/12 to 8/12.

### Ditto detector on its own

| Ditto blanks found | Written blanks called a ditto |
| ------------------ | ----------------------------- |
| 8 / 10             | 0 / 62                        |

The two misses have a faded red loop crossing the stroke; the detector abstains and the model reads
them correctly.

## Remaining errors

Both of Qwen3's remaining wrong rows are a handwritten `2` read as `A`. That makes a warehouse code
that doesn't exist, so both are flagged red. The next step targets exactly this: re-asking with the
ERP's warehouse list as a closed set of answers.

## Cost

| Pipeline     | Model calls per row | Time per row (M4) |
| ------------ | ------------------- | ----------------- |
| Row strips   | 2                   | ~11 s             |
| Cells        | 3, minus dittos     | ~30–45 s          |
