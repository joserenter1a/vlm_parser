# Teaching a Small Local Model to Read Messy Handwritten Workorders

*How an 8B vision model on a Mac scores 94%+ by changing what it was shown.*

---

Every storage job in a cold-storage warehouse starts as a printed workorder. Each row lists a pallet, a part and a quantity. A crew moves the pallets and writes on the sheet where each one went: a cooler digit and a bin code on two printed blanks. Then someone in the office types every move into the ERP by hand.

I wanted to read those sheets from a picture taken on someones iPhone and hand the office a list of moves to approve instead of type. The photos show our stock and operations, so they stay in the building. That meant small open-weight models on bare metal, not a frontier model.

The sheets are not kind to a model. Crews write in pencil or pen, often at an angle. When a pallet goes to the same place as the row above, they draw a line down through the blanks or leave them empty. When one pallet goes to two bins, they stack two lines in one row. And whoever checks the work draws red loops and strike-throughs right across the digits.

## First attempt: give the model the page

I gave Qwen2.5-VL 7B the whole photo and asked for every row as JSON. It got 21 of 36 rows right on my test set.

That number hides how bad the misses were. On the messiest page it read almost nothing correctly. It mixed up rows and invented bins on rows that only had a ditto line. Worst of all, it was confident about the wrong ones. A wrong answer that looks right is the one that ends up in the ERP.

So I changed the question to what the model actually needed to see.

## Don't ask the model what you already know

The pallet, part and quantity on each row are printed by our own system. The ERP also records which pallets were scanned onto the workorder before the sheet was printed. So I rebuild the printed rows from that history, in the same order the old report sorts them. It matched every test page exactly.

Now the model never reads a 12-character part ID again. It only reads handwriting.

The rows still need placing on the photo. On-device OCR (Apple Vision) reads the printed part IDs well, and I line them up against the expected rows with a fuzzy sequence match. Neighbouring part IDs often differ by one digit, so when the same part sits on two pallets, the pallet number printed above it breaks the tie.

## Use the form's own layout

This was the biggest single win, and it took the most mistakes to get right.

The old reporting tool fixes where every field prints, in thousandths of an inch. If I can find two printed points on a row in the photo, I can work out where everything else on that row sits. That includes the blanks the crew writes on. Two points give a rotation, a scale and a shift.

The two points I settled on are the left edge of the part ID and the right edge of the printed quantity. The quantity point only counts if OCR read exactly the number the ERP says was printed. Otherwise a handwritten correction next to it could pose as print.

Each row gets its own transform, because a phone photo is a trapezoid. The scale and tilt drift from the top of the page to the bottom. These failed before that worked:

- Using the description column as an anchor. Red loops hid it, and OCR picked up handwriting near it instead.
- Taking the tilt from the slope of the part-ID column. On one photo the keystone made the column lean the opposite way to the rows.
- Spacing rows by the height of one printed row. The report prints a small footer after every row, so every crop below the first drifted further off. Reading the report definition properly fixed it.

*[Image: one photo with the solved cell boxes drawn on each row]*

## Small questions on small crops

With every row placed, I cut three crops per row: the cooler blank, the bin blank and the quantity cell. Each one goes to the model with a narrow question and a JSON schema to fill.

The cooler prompt asks for the digit written on the line. The bin prompt asks for each line of handwriting, top to bottom, with a quantity only when an arrow and a number follow the bin. That is how a stacked split comes back as two destinations. The quantity prompt just asks for every number in the cell.

That last one came from a failure. I first asked "is the printed number circled or crossed out?" The model said yes every time. Asking it to list numbers and letting code decide which one is a correction works far better.

With Qwen3-VL 8B, cell crops got the messy page's split right for the first time. The cost is three calls per row. That's about 30 to 45 seconds a row on an M4, against about 11 for one strip per row. For a sheet someone reviews hours later, that's fine.

The weaker model didn't keep up, though. On cells, Qwen2.5-VL started inventing bins on empty blanks. Cell crops help only if the model can handle them.

## The red pen problem

Document scanners have solved a version of this for decades. Forms are printed in a "dropout" colour, and the scanner removes it so only the filled-in ink remains. I needed the reverse: remove the checker's red ink and keep the crew's pencil.

My first attempt masked red by hue and saturation and painted it over with paper colour. It missed faded loops photographed under warm light. Worse, where a loop crossed a pencil digit, painting erased part of the digit.

The version that works is simpler. I white-balance each crop so the paper comes out neutral, then turn it grey using only the red channel. In that channel red ink is almost as bright as paper, while pencil and pen stay dark. A digit under a red loop survives because it's dark where the loop is bright.

*[Image: a cell before and after red dropout, a pencil 6 under a red loop]*

## Dittos belong in code

On ditto rows the models kept doing the same thing. The crop catches the bottom of the row above's digits, and the model reads them as this row's bin. On the messy page, one model read a ditto as the wrong neighbouring bin.

A ditto is a simple shape, so I detect it before any model sees the cell. It's either an empty blank or one narrow stroke that comes down from the row above. The stroke passes through a band this row's digits never reach. Below that it runs alone to the blank, sometimes ending in an arrowhead.

I tuned it to say "not sure" rather than guess. A missed ditto just costs a model call, but a false one copies the wrong bin down the page. On the test set it found 8 of the 10 dittos and called none of the 62 written blanks a ditto. The two it missed have a faded red loop crossing the line. It hands those to the model, which reads them correctly.

## Rules in code, and a reviewer who decides

The model's answers pass through rules I can test:

- A cooler is one digit. Anything longer was the bin, read one blank too far left.
- An empty blank takes the row above's value, and the line is marked for review.
- A second number in the quantity cell, within half to one and a half times the printed one, is a corrected count.
- Split quantities have to add up.
- Every warehouse has to exist in the ERP.

Each line comes out red (a rule failed), amber (inferred, worth a look) or clean. Nothing goes into the ERP until a person approves it. When the reviewer fixes a cell, the rules re-run against a fresh warehouse list in milliseconds. That check needs no model call.

## How I measured it

Hand-labelling photos would have taken longer than building the reader. Then I realised the labels already exist. Every workorder eventually gets keyed into the ERP as transfers tagged with its number. I score each printed row against those transfers: the warehouse, and the quantity moved.

The number I watch most is the count of rows that are wrong *and* still show up clean. A red or amber row costs the reviewer a few seconds. A clean wrong row goes straight into the books.

A small command re-reads stored pages with the current code and prints every row as right, wrong-red, wrong-amber or wrong-silent. It caught several "obvious" improvements that made things worse, including the hue mask and cell crops on the weaker model.

## Where it stands

On the same 36 rows (three workorders, four pages):

- Whole page, Qwen2.5-VL 7B: 21 right.
- Row strips plus rules in code, Qwen3-VL 8B: 33 right, 1 wrong and unflagged.
- Cell crops with red dropout and ditto detection, Qwen3-VL 8B: 34 right, none wrong and unflagged.

Both remaining errors are a handwritten 2 read as the letter A. That produces a warehouse code that doesn't exist, so both are flagged red.

Thirty-six rows is a small test set. I'd treat these as early numbers, not a benchmark.

## What's next

The two remaining errors point at the next fix. The ERP knows every valid warehouse, so instead of asking the model to read a bin freely, I can ask it to choose between the codes that fit. Handwriting recognition has relied on this for a long time: a small known vocabulary makes reading much easier.

After that, every approved page becomes training data for free. The crop is already cut, and the ERP holds the answer. Once enough pages pile up, I can try few-shot examples, a small dedicated digit reader, or a LoRA fine-tune. I'll try them in that order, cheapest first.

## What I'd tell someone starting out

Before reaching for a bigger model, list what you already know about the page. Then make the model's job as small as you can and put every rule you can state in code. Measure against data you didn't label yourself, and count the errors nobody will notice.

The design notes, architecture and results are on GitHub: [vlm_parser](https://github.com/joserenter1a/vlm_parser).
