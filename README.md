# invoice-to-spreadsheet: PDF Invoice → Spreadsheet (B5)

## What this does

You add a vendor's PDF invoice to a Google Sheet as a new row, and the automation reads it for you. It pulls out the fields a bookkeeper actually uses: vendor, invoice number, invoice and due dates, line items, subtotal, tax, total and amount due. It writes them back into that row and marks the row Parsed. Nobody re-types the invoice by hand, and anything odd about the invoice (a deposit, "due upon receipt", a value it couldn't read) goes in a Notes column instead of being guessed.

## Canvas

![Make canvas after the final test run](screenshots/canvas-after-final-run.jpg)

## How it works

The Google Sheet is the queue. Each row holds one invoice. A row whose Status is `Unparsed` is waiting to be read.

1. **Google Sheets: Search Rows.** Finds up to 10 rows on the `Queue` tab where Status (column C) equals `Unparsed`. Each row becomes its own bundle, so one run handles the whole batch.
2. **HTTP: Get a file.** Downloads that row's invoice PDF from Google Drive, using the file ID in column A. *(See Deviation #2: in production this must be an authenticated Google Drive step.)*
3. **Anthropic Claude: Create a Prompt** (model `claude-sonnet-5-5`). Sends Claude the PDF itself as a PDF document block, plus an extraction prompt. Claude reads the page directly, including scanned invoices with no text layer, and replies with one JSON object containing vendor, address, invoice number, dates (YYYY-MM-DD), line items, subtotal, tax, total, amount due and notes. The prompt tells it never to guess: a missing value becomes `null` and an explanation in notes. *(See Deviation #1.)*
4. **JSON: Parse JSON.** Turns Claude's reply into named values. It strips stray code fences first, as a safety net.
5. **Tools: Set Variables.** Normalizes the fields: trims vendor, address and invoice number; re-formats dates as YYYY-MM-DD, or leaves them blank when the invoice has no calendar date; converts money to plain numbers; counts line items; falls back to the total when no separate balance is shown.
6. **Google Sheets: Update a Row.** Writes everything into the same row (columns D–P), sets Status to `Parsed`, and stamps Parsed At.

**Sheet columns:** A Invoice File ID · B Invoice File Name · C Status · D Vendor · E Vendor Address · F Invoice Number · G Invoice Date · H Due Date · I Line Items (one per line: `description | qty x unit price = amount`) · J Line Item Count · K Subtotal · L Tax · M Total · N Amount Due · O Parsed At · P Notes.

Only the fields the test invoices proved are included. See [`TEST-RECORD.md`](TEST-RECORD.md).

## What it takes to run

| Account / app | Used for | Notes |
|---|---|---|
| **Make** (make.com) | Runs the scenario | Import [`blueprints/B5-pdf-invoice-to-spreadsheet.blueprint.json`](blueprints/B5-pdf-invoice-to-spreadsheet.blueprint.json) with Scenarios → Create → ⋯ → Import Blueprint. Set to run on demand (manual). |
| **Google Sheets** (Make's Google connection) | Steps 1 and 6: the queue sheet | Needs a sheet with the 16 columns above on a tab named `Queue`. |
| **Google Drive** | Where the invoice PDFs live | The test version fetches them over HTTP from link-shared test files. Production needs an authenticated Google Drive connection (Deviation #2). |
| **Anthropic Claude** (Make's Anthropic Claude connection) | Step 3: reading the invoice | Model `claude-sonnet-5-5`. Costs one Claude call per invoice. |

### Placeholders to fill after importing

| Placeholder in the blueprint | Where | Fill with |
|---|---|---|
| `YOUR_SPREADSHEET_ID` | Step 1 (Spreadsheet) and step 6 (`/YOUR_SPREADSHEET_ID`) | Your queue sheet. Easiest: re-select it in each module's Spreadsheet dropdown. |
| `__IMTCONN__: 0` on steps 1 and 6 | Connection | Your Google (Sheets) connection |
| `__IMTCONN__: 0` on step 3 | Connection | Your Anthropic Claude connection |
| Step 2 URL (`https://drive.google.com/uc?export=download&id=…`) | HTTP: Get a file | **Replace the whole step** with Google Drive → Download a File on an authenticated Drive connection before any real invoice goes through (Deviation #2). |
| `Queue` (sheet tab name) | Steps 1 and 6 | Keep it, or change it to your tab name |
| Parsed At time zone | Step 6, `formatDate(now; …)` | Uses the Make organization's time zone. Set the organization or scenario time zone to the bookkeeper's local time. |

## Changes from the source design (deviations)

The source is the Maker Zero "PDF Invoice Parsing Flow" Make blueprint: Sheets Filter Rows → PDF.co PDF to Anything → OpenAI completion → Parse JSON → Set Variables → Sheets Update Row.

**Deviation #1: the legacy OpenAI module was replaced by Claude, and Claude reads the PDF directly (PDF.co removed).**
- *What changed:* The source's `openai-gpt-3:CreateCompletion` (gpt-4o) step became Anthropic Claude "Create a Prompt" with model `claude-sonnet-5-5`, on the owner's existing Anthropic connection. The source's PDF.co "PDF to Anything" text-extraction step was removed. Claude now receives the PDF file itself as a PDF document block and reads the page, so no separate text-extraction service is involved.
- *Why:* The OpenAI completion module in the source is legacy. The owner's build standard is Claude on the existing Anthropic connection. There was no PDF.co connection in the owner's Make team, and the owner ruled to drop PDF.co rather than sign up for it. Reading the PDF directly also handled the scanned test invoice, which has no text layer. A plain text scrape would have returned nothing for that file.
- *Also modernized:* The source extracted three fields (Total, Line Items, From Address) into a hard-coded demo sheet and had no queue filter, so it always took the first row. This build extracts the bookkeeper fields listed above, filters on `Status = Unparsed`, processes up to 10 rows per run, and marks each row Parsed. The source's hard-coded spreadsheet, workbook name, demo-only `canadapost` page rule and connection labels do not carry over.

**Deviation #2: Google Drive "Download a file" was replaced by HTTP "Get a file" for the test.**
- *What changed:* Step 2 downloads the PDF with Make's HTTP "Get a file" module, which needs no connection. It uses Google Drive's direct-download link for the file ID in column A. For the test, the three dummy invoice PDFs, and only those three, were shared "anyone with the link (viewer)" so this step could fetch them. The queue sheet stayed private.
- *Why:* Make's Google Drive modules need a Google *Restricted* connection. The owner's team has exactly one, it is signed in to a different account, and its refresh token is invalid. The build rules forbid creating or reauthorizing connections, and the owner chose not to change a shared connection's identity just to unblock a test. So the owner ruled for the HTTP route for the test only.
- ⚠️ **Production must replace the HTTP fetch with an authenticated Google Drive connection; do not fetch real invoices from shared links.** A link-shared invoice can be opened by anyone who has or guesses the link. Use Google Drive → Download a File on a Drive connection for the account that owns the invoices, and map its `File name` and `Data` into step 3's PDF document block (`pdfFileName` / `pdfFileData`).

## What a production version adds

- **Authenticated Drive download** in place of the HTTP fetch (Deviation #2). Real invoices stay private.
- **Error handling.** Add an error route on step 3 (Claude) and step 4 (Parse JSON): on failure, set the row's Status to `Error` with the error message in Notes, and continue with the next row (Make "Resume"/"Ignore" directive), so one bad PDF doesn't stop the batch or leave a row stuck at `Unparsed` forever. Add Make's built-in retry ("Break" with automatic re-run) for temporary HTTP, Claude and Sheets failures.
- **A review flag, not silent trust.** Set Status to `Needs review` instead of `Parsed` when Due Date is blank, any money field is blank, Notes mention something unreadable, or the line amounts don't add up to the subtotal (one more Set Variables check). In the test, invoice C's "Upon receipt" due date would be flagged this way.
- **Currency formatting** on columns K–N, so `2718.9` displays as `$2,718.90`. The stored value is already exact.
- **Duplicate protection.** Before writing, check whether the vendor + invoice number pair already exists, so an invoice forwarded twice isn't booked twice.
- **Intake.** A Drive "watch folder" or email-attachment trigger that adds the `Unparsed` row automatically, then a schedule (e.g. every 15 minutes) instead of manual runs.
- **Monitoring.** Make's scenario-error email notifications on, a weekly glance at the scenario's history, and an alert if any row stays `Unparsed` or `Error` for more than a day.
- **A named person responsible for the result:** for example, the bookkeeper who signs off the `Needs review` rows each day and owns the scenario's error emails. Automation fills the sheet; a person is accountable for what gets paid from it.

## Test evidence

- [`TEST-RECORD.md`](TEST-RECORD.md): one final run, each PDF next to its row, field by field, including the scanned invoice C.
- [`screenshots/`](screenshots/): the canvas, the sheet before and after the final run, and a preview image of each test invoice.
- [`test-data/`](test-data/): the three fictional invoices used, and the sheet's values after the final run (CSV).

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
