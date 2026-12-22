# Round reset and score state invariants

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Define expected state after a new round, retry, hint use, correct answer, and game restart. Identify score invariants and tests preventing stale answers or duplicated points. This is a proposed QA checklist, not a statement that all cases are handled.

## Review checklist

- Confirm actual application behavior and repository evidence before treating recommendations as implemented.
- Define responsible roles, permissions, and required approvals.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context while avoiding unnecessary personal or sensitive data.
- Record assumptions, unresolved questions, and follow-up work.

## Verification notes

- Review relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual application as it evolves.
