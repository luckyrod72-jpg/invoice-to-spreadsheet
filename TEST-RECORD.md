# B5 Test Record — PDF Invoice → Spreadsheet

Everything on this page comes from **one final run**, start to finish: the PDFs that went in, the module output from that run, and the finished sheet from that run.

| | |
|---|---|
| Scenario | B5 — PDF Invoice → Spreadsheet (TEST), Make, on demand (manual run only) |
| Run type | Manual ("Run once") |
| Started | 2026-12-02 09:50:56 PT (17:50:56 UTC) |
| Duration | 22.9 seconds |
| Operations / credits | 16 operations, 16 credits |
| Result | Success: all 6 modules green, 3 bundles through every step after Search Rows |
| Model | `claude-sonnet-5-5` on the existing Anthropic connection |
| Test data | 3 fictional invoices made for this test, plus a test sheet made for this test. No real invoice, vendor or workbook was used. |

## Before and after

Before the final run, all three rows are marked Unparsed and the extracted columns are empty:

![Sheet before final run](screenshots/sheet-before-final-run.png)

After the final run, all three rows are marked Parsed and every extracted column is filled:

![Sheet after final run](screenshots/sheet-after-final-run.png)

Canvas right after the run (operation count on every module):

![Canvas after final run](screenshots/canvas-after-final-run.jpg)

The full cell values are in [`test-data/sheet-after-final-run.csv`](test-data/sheet-after-final-run.csv). Drive file IDs are replaced with `DUMMY_FILE_ID_A/B/C`, and blurred in the screenshots.

## Scorecard

| Invoice | What makes it hard | Fields checked | Matched | Missed |
|---|---|---|---|---|
| A: Juniper Hollow Office Supply | Clean digital PDF, 3 lines, 8.25% tax, MM/DD/YYYY dates | 12 | 12 | 0 |
| B: Copperleaf Facilities Services | Clean digital PDF, 6 lines, $0 tax, dates written out in words, fractional unit price ($0.35 × 850) | 12 | 12 | 0 |
| C: Quillmark Print Studio (imperfect) | Scanned look: no text layer, rotated, blurred, speckled, typewriter font; due date "Upon receipt"; TOTAL and BALANCE DUE differ because of a deposit | 12 | 12 | 0 |

The 12 fields checked per invoice are: vendor, vendor address, invoice number, invoice date, due date, line items (every description, quantity, unit price and amount), line-item count, subtotal, tax, total, amount due, and status = Parsed.

**Display note (not a miss):** the sheet shows `2718.9` and `439.5`, not `2,718.90` and `439.50`. The values are numerically exact. The test sheet has no currency formatting on those columns; a production sheet would add it.

---

## Invoice A: Juniper Hollow Office Supply (fictional)

<img src="screenshots/invoice-A-juniper-hollow-preview.png" width="520" alt="Invoice A">

| Field | On the PDF | In the sheet row | Match |
|---|---|---|---|
| Vendor | Juniper Hollow Office Supply | Juniper Hollow Office Supply | ✅ |
| Vendor address | 412 Fictional Way / Reno, NV 89500 | 412 Fictional Way, Reno, NV 89500 | ✅ |
| Invoice number | Invoice #: JH-1042 | JH-1042 | ✅ |
| Invoice date | 11/03/2026 | 2026-11-03 | ✅ |
| Due date | 12/03/2026 | 2026-12-03 | ✅ |
| Line items | Copy paper 4 × $48.99 = $195.96 · Toner 2 × $89.50 = $179.00 · Desk organizer 3 × $14.25 = $42.75 | the same 3 lines, same quantities, prices and amounts | ✅ |
| Line-item count | 3 | 3 | ✅ |
| Subtotal | $417.71 | 417.71 | ✅ |
| Tax | $34.46 (8.25%) | 34.46 | ✅ |
| Total | $452.17 | 452.17 | ✅ |
| Amount due | $452.17 (no deposit) | 452.17 | ✅ |
| Status | — | Parsed | ✅ |

Notes the flow wrote: *Terms: Net 30. Dates are printed as 11/03/2026 and 12/03/2026 and were read as MM/DD/YYYY (US vendor); this matches the Net 30 terms. Sales tax is 8.25%…*

## Invoice B: Copperleaf Facilities Services (fictional)

<img src="screenshots/invoice-B-copperleaf-preview.png" width="520" alt="Invoice B">

| Field | On the PDF | In the sheet row | Match |
|---|---|---|---|
| Vendor | Copperleaf Facilities Services | Copperleaf Facilities Services | ✅ |
| Vendor address | 88 Placeholder Blvd, Unit 12 / Las Cruces, NM 88000 | 88 Placeholder Blvd, Unit 12, Las Cruces, NM 88000 | ✅ |
| Invoice number | CFS-2026-0187 | CFS-2026-0187 | ✅ |
| Invoice date | November 14, 2026 | 2026-11-14 | ✅ |
| Due date | November 29, 2026 | 2026-11-29 | ✅ |
| Line items | Janitorial 1 × $1,250.00 · Carpet 3 × $175.00 · Windows 1 × $420.00 · Restroom 1 × $96.40 · Floor wax 850 × $0.35 = $297.50 · After-hours 2 × $65.00 | the same 6 lines, same quantities, prices and amounts | ✅ |
| Line-item count | 6 | 6 | ✅ |
| Subtotal | $2,718.90 | 2718.9 | ✅ |
| Tax | $0.00 | 0 | ✅ |
| Total | $2,718.90 | 2718.9 | ✅ |
| Amount due | $2,718.90 (no deposit) | 2718.9 | ✅ |
| Status | — | Parsed | ✅ |

Notes the flow wrote: *Terms: Net 15… Tax is $0.00; invoice states services are not taxable… Currency is not explicitly stated; USD is inferred from the $ symbols and US addresses… Line items sum to the subtotal.*

## Invoice C: Quillmark Print Studio (fictional), the imperfect case

<img src="screenshots/invoice-C-quillmark-scanned-preview.png" width="520" alt="Invoice C">

This PDF is a single JPEG image with **no text layer** (`pdftotext` returns nothing), rotated 1.8°, blurred, speckled and low-contrast, in a typewriter font. It also has two traps on purpose:
1. The due date is **"Upon receipt"**, which is not a calendar date.
2. It shows **TOTAL $465.87**, then **Less deposit received −$200.00**, then **BALANCE DUE $265.87**.

The invoice was **not** fixed or cleaned up to make it pass. This is what the flow actually did:

| Field | On the PDF | In the sheet row | Match |
|---|---|---|---|
| Vendor | Quillmark Print Studio | Quillmark Print Studio | ✅ |
| Vendor address | 7 Imaginary Ln / Flagstaff, AZ 86000 | 7 Imaginary Ln, Flagstaff, AZ 86000 | ✅ |
| Invoice number | QPS 3391 | QPS 3391 | ✅ |
| Invoice date | Nov 21st, 2026 | 2026-11-21 | ✅ |
| Due date | Upon receipt | *(blank)*, with "Due date is 'Upon receipt' (no calendar date)" in Notes | ✅ (correct handling: no date was invented) |
| Line items | Business cards 2 × $64.00 · Banner 1 × $189.00 · Rush fee 1 × $40.00 · Proof revisions 1.5 × $55.00 = $82.50 | the same 4 lines, including the 1.5-hour quantity | ✅ |
| Line-item count | 4 | 4 | ✅ |
| Subtotal | $439.50 | 439.5 | ✅ |
| Tax | $26.37 (6%) | 26.37 | ✅ |
| **Total** | TOTAL $465.87 | **465.87** (the invoice total, before the deposit) | ✅ |
| **Amount due** | BALANCE DUE $265.87 | **265.87** (after the $200 deposit) | ✅ |
| Status | — | Parsed | ✅ |

**Which total the flow picked:** it did not have to pick one. The sheet has separate Total and Amount Due columns. The flow put TOTAL ($465.87) in Total and BALANCE DUE ($265.87) in Amount Due, and wrote the $200 deposit into Notes.

**What it did with "Upon receipt":** it left Due Date blank (no invented date) and recorded the actual wording in Notes. A bookkeeper sorting by due date will see this row with no due date, so in production that blank should get a review flag (see the README).

**Something the flow caught that I did not plant on purpose:** the footer says *"50% deposit received"*, but $200 is not 50% of $465.87. That was an authoring error in the dummy invoice. The flow noticed it and wrote: *"note: 200.00 is not exactly 50% of the 465.87 total."* It also noted that the invoice number was read from a noisy scan and a hyphen might be hidden ("QPS 3391" vs "QPS-3391"). The PDF really does print "QPS 3391", so the value is correct and the caveat is honest.

**Miss on C:** none in the extracted values.

---

## Claude's raw output for each bundle in this run

Make shows the Anthropic module's reply in the `rawResponse` field. These are copied from the run inspector (operations 1–3 of 3).

**Operation 1 (Invoice A)**, stop reason `end_turn`:
```json
{"vendor_name":"Juniper Hollow Office Supply","vendor_address":"412 Fictional Way, Reno, NV 89500","invoice_number":"JH-1042","invoice_date":"2026-11-03","due_date":"2026-12-03","currency":"USD","line_items":[{"description":"Copy paper, 8.5x11, case of 10 reams","quantity":4,"unit_price":48.99,"amount":195.96},{"description":"Black toner cartridge, high yield","quantity":2,"unit_price":89.5,"amount":179.00},{"description":"Desk organizer, mesh, 5 compartment","quantity":3,"unit_price":14.25,"amount":42.75}],"line_items_text":"Copy paper, 8.5x11, case of 10 reams | 4 x 48.99 = 195.96\nBlack toner cartridge, high yield | 2 x 89.50 = 179.00\nDesk organizer, mesh, 5 compartment | 3 x 14.25 = 42.75","subtotal":417.71,"tax":34.46,"total":452.17,"amount_due":452.17,"notes":"Terms: Net 30. Dates are printed as 11/03/2026 and 12/03/2026 and were read as MM/DD/YYYY (US vendor); this matches the Net 30 terms. Sales tax is 8.25%. No deposits or payments are shown, so amount_due equals total. The document is marked as a test document with a fictional vendor and buyer."}
```

**Operation 2 (Invoice B)**, stop reason `end_turn`:
```json
{"vendor_name":"Copperleaf Facilities Services","vendor_address":"88 Placeholder Blvd, Unit 12, Las Cruces, NM 88000","invoice_number":"CFS-2026-0187","invoice_date":"2026-11-14","due_date":"2026-11-29","currency":"USD","line_items":[{"description":"Monthly janitorial service - November","quantity":1,"unit_price":1250.00,"amount":1250.00},{"description":"Carpet deep clean, conference rooms","quantity":3,"unit_price":175.00,"amount":525.00},{"description":"Window washing, exterior, 2 floors","quantity":1,"unit_price":420.00,"amount":420.00},{"description":"Restroom supply restock","quantity":1,"unit_price":96.40,"amount":96.40},{"description":"Floor wax and buff, lobby (sq ft)","quantity":850,"unit_price":0.35,"amount":297.50},{"description":"After-hours service surcharge","quantity":2,"unit_price":65.00,"amount":130.00}],"line_items_text":"Monthly janitorial service - November | 1 x 1250.00 = 1250.00\nCarpet deep clean, conference rooms | 3 x 175.00 = 525.00\nWindow washing, exterior, 2 floors | 1 x 420.00 = 420.00\nRestroom supply restock | 1 x 96.40 = 96.40\nFloor wax and buff, lobby (sq ft) | 850 x 0.35 = 297.50\nAfter-hours service surcharge | 2 x 65.00 = 130.00","subtotal":2718.90,"tax":0,"total":2718.90,"amount_due":2718.90,"notes":"Terms: Net 15 (due date 2026-11-29 is printed on the invoice). Tax is $0.00; invoice states services are not taxable in this test jurisdiction. No deposits or payments shown, so amount due equals total. Currency is not explicitly stated; USD is inferred from the $ symbols and US addresses. The document is marked as a test document with a fictional vendor and buyer. Line items sum to the subtotal."}
```

**Operation 3 (Invoice C, scanned)**, stop reason `end_turn`:
```json
{"vendor_name":"Quillmark Print Studio","vendor_address":"7 Imaginary Ln, Flagstaff, AZ 86000","invoice_number":"QPS 3391","invoice_date":"2026-11-21","due_date":null,"currency":"USD","line_items":[{"description":"Business cards, 2-sided, 500 ct","quantity":2,"unit_price":64.00,"amount":128.00},{"description":"Vinyl banner 3x8 ft w/ grommets","quantity":1,"unit_price":189.00,"amount":189.00},{"description":"Rush fee","quantity":1,"unit_price":40.00,"amount":40.00},{"description":"Design proof revisions (hourly)","quantity":1.5,"unit_price":55.00,"amount":82.50}],"line_items_text":"Business cards, 2-sided, 500 ct | 2 x 64.00 = 128.00\nVinyl banner 3x8 ft w/ grommets | 1 x 189.00 = 189.00\nRush fee | 1 x 40.00 = 40.00\nDesign proof revisions (hourly) | 1.5 x 55.00 = 82.50","subtotal":439.50,"tax":26.37,"total":465.87,"amount_due":265.87,"notes":"Due date is 'Upon receipt' (no calendar date). Sales tax is 6%. Less deposit received: 200.00. Footer says '50% deposit received 11/10 - balance due on pickup' (note: 200.00 is not exactly 50% of the 465.87 total). Invoice number is printed as 'QPS 3391' in a noisy scan; a hyphen between QPS and 3391 may be obscured. Currency assumed USD from the $ symbols and US addresses; no currency code is printed. Document is marked as a test document with a fictional vendor and buyer. Bill-to: Desert Pine Test Co. (fictional), 900 Sample Ave, Suite 4, Henderson, NV 89000."}
```

## Runs before the final run (disclosed, not part of the result)

Two earlier attempts stopped before writing anything to the sheet, so the rows stayed Unparsed. Both were build bugs, and both were fixed before the final run:

1. **12:48 ET**: the Anthropic module rejected `max_tokens` because the blueprint sent it as the text `"2048"`, not a number. Fixed by sending the number 2048.
2. **12:49 ET**: Claude's reply for invoice A was correct, but Parse JSON got an empty input. In this version of Make's Anthropic module the reply text is in `rawResponse`, not `textResponse`. Fixed by mapping Parse JSON to `3.rawResponse`.

The "before" screenshot above was taken again just before the final run. The sheet had not changed.

## Test inputs

- [`pdfs/test-invoice-A-juniper-hollow.pdf`](test-data/test-invoice-A-juniper-hollow.pdf): clean, 3 line items, total $452.17
- [`pdfs/test-invoice-B-copperleaf.pdf`](test-data/test-invoice-B-copperleaf.pdf): clean, 6 line items, total $2,718.90
- [`pdfs/test-invoice-C-quillmark-scanned.pdf`](test-data/test-invoice-C-quillmark-scanned.pdf): image-only scan, 4 line items, total $465.87, balance due $265.87

Every vendor, buyer, address, phone number (555-01xx) and email (`example.com`) on these invoices is invented, and each PDF is labeled as a test document in its footer. These three PDFs were shared by link only so the HTTP step could fetch them (see Deviation #2 in the README).
