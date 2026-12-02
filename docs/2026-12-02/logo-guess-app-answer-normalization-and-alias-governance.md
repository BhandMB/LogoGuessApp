# Logo Guess App Answer Normalization and Alias Governance

## Purpose

Accept reasonable answer variants without accidentally accepting unrelated names.

## Normalization rules

Define case folding, whitespace handling, punctuation treatment, Unicode normalization, and approved abbreviation behavior. Keep transformations deterministic and avoid broad fuzzy matching unless separately evaluated.

## Alias governance

Maintain an explicit alias list for each question with a reviewer and rationale. Avoid aliases that collide with another question's canonical answer. Treat brand renames and regional names as versioned content changes.

## Feedback

When an answer is rejected, provide a useful hint without exposing the canonical answer. Do not disclose internal matching rules in a way that makes unrelated answers pass.

## Verification scenarios

Test canonical names, approved aliases, punctuation variants, Unicode characters, near-miss spellings, and collisions between questions.

## Acceptance criteria

Normalization and alias policy are documented, reviewed, versioned, and tested against positive and negative examples.
