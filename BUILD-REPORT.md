# B5 Build Report: PDF Invoice → Spreadsheet

**Builder:** Claude (sole builder on B5) · **Date:** 2026-12-02 · **Status: DONE**

## What was built
- A Make scenario in the owner's org and team, created through his signed-in browser session. No API token was created or used. It is **on demand (manual run only)** and inactive.
- Chain: Google Sheets Search Rows (Status = Unparsed, up to 10) → HTTP Get a file → Anthropic Claude Create a Prompt (`claude-sonnet-5-5`, PDF sent as a document block) → JSON Parse → Tools Set Variables → Google Sheets Update a Row (fields written, Status = Parsed).
- Connections used, all pre-existing: the Google connection for the Sheets steps and the funded Anthropic connection named in the registry. **No connection was created, reauthorized or edited.** The Gmail connection wasn't needed.
- Test assets, all fictional: a Drive folder holding three invoice PDFs and a queue sheet (tab `Queue`). Only the three PDFs are link-shared (viewer). The sheet is private.

## Test result (one final run: 16 operations, 22.9 s, success)
| Invoice | Fields checked | Matched | Miss |
|---|---|---|---|
| A: clean, 3 lines, $452.17 | 12 | 12 | none |
| B: clean, 6 lines, $2,718.90, $0 tax | 12 | 12 | none |
| C: scanned (no text layer), "Upon receipt", TOTAL $465.87 vs BALANCE DUE $265.87 | 12 | 12 | none |

For C, the flow put TOTAL ($465.87) in **Total** and BALANCE DUE ($265.87) in **Amount Due**, left **Due Date blank**, and wrote "Upon receipt" and the $200 deposit into Notes. It also caught a real inconsistency in the dummy invoice: the footer says "50% deposit", but $200 isn't 50% of $465.87. Display note: the sheet shows `2718.9`/`439.5` (values exact, no currency formatting on the test sheet).

Two earlier attempts failed before writing anything (a `max_tokens` type error, then a wrong output field name, `textResponse` vs `rawResponse`). Both were fixed before the final run and both are disclosed in the test record.

## Deviations from the source design
1. **Legacy OpenAI module → Claude on the existing Anthropic connection, which reads the PDF directly. PDF.co removed.** There was no PDF.co connection in the team; the owner ruled to drop it.
2. **Google Drive "Download a file" → HTTP "Get a file", for the test only.** The only Google Restricted connection is on another account and has an invalid token. The owner ruled not to reauthorize it or create a new one. **Production must replace the HTTP fetch with an authenticated Google Drive connection; do not fetch real invoices from shared links.**

Also changed: a queue filter (Status = Unparsed) and batch processing were added; the source had neither and always took the first row. Fields expanded from 3 to the bookkeeper set. Demo sheet IDs and labels were dropped.

## Placeholders the owner must fill (in the exported blueprint)
- `YOUR_SPREADSHEET_ID` (steps 1 and 6)
- Connection on steps 1 and 6 (Google Sheets) and step 3 (Anthropic): set to `0` in the export, pick on import
- Step 2: replace the HTTP fetch with Google Drive → Download a File on an authenticated Drive connection before any real invoice goes through
- Parsed At time zone: follows the Make org time zone (the test stamped Eastern time)

## Blueprint export and sanitization
Make's own export couldn't be copied straight out of the browser: the browser tool blocks page text that looks like encoded data or a query string. So the delivered blueprint was **rebuilt from the exact definition sent to Make**, with the two fixes applied and the two defaults Make adds on save (`useColumnHeaders: false`, `slots: null`). It was then **verified against the live export inside the page**: SHA-256 hashes of every module's module ID, version, parameters and mapper match all 12 of 12. The only differences from the live scenario are the deliberate placeholders. UI-only metadata (labels, positions cache) is not included; Make rebuilds it on import.

I searched the blueprint for: `@`, gmail, the owner's domains and account names, api_key/apikey/token/secret/Bearer/sk-, hook/webhook, every real Drive/sheet/folder ID, all connection/team/org/scenario IDs, the fictional vendor names, the owner's and source author's business names, the source demo workbook name, make.com zone, and TEST. **0 hits,** apart from the `max_tokens` setting matching "token".

## Housekeeping
- Live in the owner's Make: scenario "B5 — PDF Invoice → Spreadsheet (TEST)", inactive, on demand.
- Live in the owner's Drive: the folder "B5 Invoice Parsing TEST (dummy data)": 3 link-shared dummy PDFs plus the private queue sheet, now showing the final run's results. Turn off the link sharing or delete the folder when the test evidence is no longer needed.
