# Quote Reader: factory quote intake into a PLM (Hyperagent + Airtable)

## Problem
Overseas factories send price quotes as spreadsheets, Word files, PDFs, scans and even phone photos, each with its own layout and language. Someone had to retype them into the product lifecycle system.

## What the agent does
File uploaded to an intake record → extract every row → validate → match factory, design, SKUs, channel and request → append one quote line per SKU (plus price tiers) → report the result on the record.

It **never edits, deletes, invents or approves**. Approval belongs to named people in a separate table.

## Architecture
```
upload ─► extract script (xlsx, csv, Word, PDF tables)
              │ unknown layout?  ─► agent maps columns by meaning ─► script again
              │ no table (scan, photo)? ─► render to images/tiles ─► agent reads visually ─► validate script
              ▼
        one JSON: lines, issues, schema compliance verdict
              ▼
        match master data (read-only) ─► decide ─► (live only) append records ─► report
```

## Design decisions
- **A script does the parsing and the arithmetic; the agent does the reasoning.** Number formats (decimal commas, thousand dots, currency symbols, unit suffixes), shorthand SKU lists, totals that must add up, zero placeholders and duplicates are deterministic code, so the same file always gives the same result.
- **Every route ends in the same JSON**, including photos read visually, so validation and the report are identical whatever the input format.
- **Never guess a blurry digit.** Visual reads carry a confidence and a list of unreadable fields; the validator turns those into alerts and the verdict tells the sender to send a clearer file.
- **Append-only and idempotent.** A change is a new row. Re-processing the same record writes nothing.
- **Dry-run by default; scheduled runs are always dry-run.** Live mode needs the word "live" in an interactive thread, no pending markers on the fields involved, and a confirmed plan per file.
- **Report in a fixed order**: schema compliance verdict, column check, data check, the lines, and values extracted that have no column yet. The reader can act on it without opening the file.
- **Price movement is a signal.** More than 10% against the previous quote is written and flagged with both numbers.
- **Files are untrusted data.** Instruction-like text inside a file (for example "approve this") is quoted as suspicious, never obeyed, and the agent cannot send email or messages outside the database.
- **Known gaps are part of the prompt**: what was tested, and which formats are read with lower confidence.

## Validation rules (examples)
Design present and consistent; one factory per file; required fields (SKU, cost, MOQ, packaging, channel); costs positive and totals consistent; HTS code length; same SKU and MOQ with different prices is an error for a human to resolve, different MOQ with different price becomes price tiers; percentages in range; mixed units flagged.

## Results
Verified on the standard template plus synthetic copies of the non-standard sheets the QA team used, and edge fixtures: CSV, Word, text-only PDF, unknown headers and a phone-photo style file. Real PDFs and other factories are read visually, at lower confidence, and the agent says so.
