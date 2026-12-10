# LogoGuess localization and answer-alias governance

## Localization model
Separate display names, localized hints, accepted answers, and canonical content identifiers. Define supported locales and fallback behavior when a translation is missing. Keep scoring and question identity independent of the displayed language.

## Alias review
Aliases should cover legitimate spelling, spacing, and localized variants without accepting unrelated answers. Record why an alias was added and review ambiguous cases. Normalize consistently while preserving distinctions that matter for brand names.

## Verification
Test locale switching mid-session, missing translations, Unicode input, alternate spellings, overly broad aliases, and persisted progress across content versions. Confirm all locales resolve to the same canonical question and scoring result.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
