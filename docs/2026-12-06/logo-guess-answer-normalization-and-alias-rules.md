# Answer normalization and alias rules

## Goal
Accept reasonable answer variants while keeping scoring deterministic and resistant to accidental false positives.

## Normalization
Define Unicode normalization, case folding, whitespace trimming, punctuation handling, and treatment of common separators. Avoid transformations that collapse materially different names.

## Alias register
Maintain reviewed aliases for abbreviations, former names, regional spellings, and common transliterations. Store the canonical answer separately from accepted aliases and record provenance for each alias.

## Matching
Use exact normalized matching by default. Any fuzzy matching must have a documented threshold, explainable behavior, and tests for near-miss brand names.

## Tests
Cover leading/trailing spaces, punctuation, Unicode variants, aliases, ambiguous short answers, and incorrect answers that differ by one meaningful character.