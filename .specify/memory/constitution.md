<!--
SYNC IMPACT REPORT (temporary scratch material — remove before commit)
=========================
Version change: none (first edition) → 1.0.0
Modified principles: N/A (first edition)
Added sections:
  - Core Principles (8 principles from user input)
  - Data Integrity (replaces SECTION_2_NAME)
  - Development Principles (replaces SECTION_3_NAME)
  - Governance
Removed sections: N/A
Deferred TODOs: None
-->

# household-ledger Constitution

## Core Principles

### I. Privacy (NON-NEGOTIABLE)
Real bills, exports, extracted values, addresses, account numbers, meter IDs, and secrets never enter the repository, including specs, plans, prompts, tests, and logs. Provider names are allowed. Real documents live outside the repository and are processed only by a local model. All test data is synthetic, generated from scratch.

Rationale: This is a household utility tracker. Customer data must never leak into a public codebase.

### II. Access control
Every table has row level security, document storage is private, open sign-ups are disabled, and secret or service_role keys never reach the front end or the model.

Rationale: Defense in depth. No single layer of protection is sufficient.

### III. Review before confirmation
Extracted values stay unconfirmed until a person approves them. Uncertain or invalid values are flagged, never guessed.

Rationale: Automated ingestion is advisory only. Humans remain the final authority on data accuracy.

### IV. Deterministic code first
Parse structured exports with scripts. Validation and database writes happen only in tested code. The model gets no raw SQL access.

Rationale: Deterministic code is testable and auditable. LLMs are a fallback for unstructured documents.

### V. Traceability
Keep original documents, and link each record to its source. Re-importing a document creates no duplicates.

Rationale: Every data point must be auditable back to its origin. Deduplication preserves data integrity.

## Data Integrity

### VI. Honest trends
Preserve actual billing periods and units. Label estimated reads and prorated values.

Rationale: Trends are only useful if they reflect reality. Estimates and prorations must be clearly marked.

### VII. Testing
Parsers, validation, proration, and access rules have automated tests.

Rationale: Automated testing catches regressions before they reach production data.

## Development Principles

### VIII. Simplicity
Build thin end-to-end slices. Add no line items, budgeting, alerts, multi-user support, or native mobile app without amending this constitution.

Rationale: Scope creep is the enemy of shipping. New features require constitutional amendment.

## Governance

Amendment procedure: Propose changes to this constitution in a pull request. All amendments require explicit approval before merging.

Versioning policy: Semantic versioning (MAJOR.MINOR.PATCH). MAJOR for backward incompatible governance changes. MINOR for new principles or materially expanded guidance. PATCH for clarifications, wording, and non-semantic refinements.

Compliance review: All PRs and commits must verify compliance with this constitution. Conflicts must be resolved before merging.

**Version**: 1.0.0 | **Ratified**: 2027-01-01 | **Last Amended**: 2027-01-01
