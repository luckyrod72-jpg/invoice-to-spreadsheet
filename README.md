# PDF Invoice → Spreadsheet

A Make automation that reads vendor PDF invoices for you: drop an invoice into a spreadsheet queue, and the bookkeeping fields come back filled in — no re-typing.

## The problem it solves

Every invoice that arrives as a PDF has to be keyed into the books by hand: slow, dull, and error-prone in exactly the fields that matter — amounts, dates, invoice numbers. Scanned invoices make it worse, because there's no text layer for ordinary extraction tools to read.

## What it does

- The spreadsheet is the queue. Each row holds one invoice; a row marked Unparsed is waiting to be read.
- The AI reads the invoice page directly — including scanned invoices with no text layer — and extracts the fields a bookkeeper actually uses: vendor, invoice number, invoice and due dates, line items, subtotal, tax, total, and amount due.
- The row is written back and marked Parsed.
- Anything odd goes in a Notes column instead of being guessed: a deposit, "due upon receipt," a value that couldn't be read. A missing value is recorded as missing — never invented.

## Evidence it works

One final run over three fictional test invoices, documented field by field in `TEST-RECORD.md`, with the canvas, the sheet before and after, and a preview of each invoice in `screenshots/`, and the invoices themselves plus the resulting sheet values in `test-data/`:

- All three invoices parsed into the sheet, including invoice C — a scan with no text layer, whose "upon receipt" due date was flagged in Notes rather than forced into a date.

## Stack

Make · Google Sheets · Google Drive · Anthropic Claude

## What a client version looks like

Your invoices arriving through an authenticated Drive watch folder or straight from email attachments, on a schedule instead of a manual run — with rows that need a human (blank amounts, totals that don't add up, anything unreadable) flagged for review instead of trusted silently, and your bookkeeper named as the person who signs off the exceptions. Automation fills the sheet; a person is accountable for what gets paid from it.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
