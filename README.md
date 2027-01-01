# household-ledger

Self-owned tracking for gas, electric, water, and more. OpenCode skills and a local LLM turn bills into structured Supabase data, with a front end to visualize usage and spending.

> **Status:** Planning. The features below describe the intended v1.

## Goal

Show how my household's gas, electric, and water usage changes over time, and what my home costs.

"Cost" means the bills ingested here, not mortgage, taxes, insurance, or repairs.

## How it works

1. Drop a bill (PDF) or export (CSV, Green Button) into a watched folder.
2. Run ingestion. Scripts parse structured exports, and a local LLM handles documents.
3. Review the extracted values and any warnings.
4. Approve to save them to Supabase, without duplicates.
5. View trends in a responsive web app.

## What gets recorded

- **Usage:** service, start and end dates, quantity, unit, and whether the read was estimated
- **Cost:** one total per bill
- **Source:** the original document, linked to every record taken from it

## Views

- Usage over time, as average daily usage
- Monthly usage and cost, prorated by day and labeled as estimates
- Year-over-year comparison

## Principles

- **Review before saving.** Model output is unconfirmed until approved.
- **Scripts over prompts.** Validation and database writes happen in tested code. The model never gets admin keys or raw SQL access.
- **Keep the originals.** Data can be audited and re-extracted later.
- **Private by default.** The code is public; the household data is not.

Document parsing happens locally. If Supabase is hosted, extracted data and any uploaded documents are stored in the cloud.

## Privacy

- Real bills, exports, and the watched folder live outside the repo.
- All sample data is synthetic, generated from scratch rather than redacted.
- Code, prompts, and tests contain no addresses, account numbers, or meter IDs.
- Secrets, including the Supabase secret or `service_role` key, are never committed.
- Row level security is on for every table, document storage is private, and open sign-ups are disabled.
- The front end requires authentication.

Provider names may appear in parsers and skills.

## Validation

- Meter reads agree with reported usage, where reads are available
- No unexpected gaps or overlaps between billing periods
- Unusual values are flagged for review

## Planned layout

```
supabase/   schema and migrations
skills/     OpenCode ingestion skills
scripts/    parsers, validation, database writes
app/        web front end
samples/    synthetic test documents
```

## Roadmap

**v1:** gas, electric, and water ingestion, review, and trend views

**Next:** weather adjustment using heating and cooling degree days

**Later:** internet, phone, and other subscriptions

**Out of scope for now:** line items and rate tiers, budgeting, alerts, multi-user support, native mobile app
