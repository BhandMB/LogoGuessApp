# LogoGuessApp answer normalization and alias rules

## Purpose
Make answer checking fair across capitalization, spacing, punctuation, and common brand-name variants without accepting unrelated answers.

## Normalization
Apply Unicode normalization, trim leading/trailing whitespace, collapse repeated internal spaces, and compare case-insensitively using a locale-independent rule. Define treatment of punctuation and symbols explicitly; do not remove characters that distinguish meaningful brand names.

## Aliases
Maintain an explicit alias list for abbreviations, former names, and widely accepted spelling variants. Each alias should map to one canonical answer and include a short rationale or provenance note. Avoid broad substring matching because it can create false positives.

## Scoring
Normalize the submitted answer, compare against canonical forms and approved aliases, then award points once per round. Repeated submissions after a correct answer must not increase score.

## Acceptance checks
- Leading/trailing spaces and case differences do not cause unfair rejection.
- Approved aliases are accepted.
- Similar but incorrect names are rejected.
- Unicode and punctuation cases follow documented rules.
- A correct answer can only score once.

## Content maintenance
Review aliases whenever a logo or brand entry is added. Keep answer keys separate from UI display labels.
