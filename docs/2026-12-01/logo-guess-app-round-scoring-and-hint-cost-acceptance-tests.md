# Logo Guess App Round Scoring and Hint Cost Acceptance Tests

## Purpose

Make scoring and hint costs deterministic and explainable to players.

## Scoring contract

Document points for a correct answer, penalties for hints, behavior for skipped questions, and whether response time affects score. Define rounding and minimum-score behavior. Keep scoring rules versioned so saved sessions remain interpretable.

## Answer evaluation

Normalize only intentional differences such as case, whitespace, and approved aliases. Avoid fuzzy matching that accepts unrelated brands. Ensure hints do not change the answer key.

## Acceptance scenarios

- Correct canonical answer awards the expected score.
- Approved alias is accepted consistently.
- Incorrect answer does not award points.
- Each hint applies its documented cost once.
- Repeated hint requests do not double-charge.
- Skip and timeout follow the same documented rules.
- Score never drops below the defined minimum.
- Restored sessions retain the scoring version used at start.

## UI feedback

Show score changes and hint costs clearly. Announce relevant updates to assistive technology and avoid relying only on color.

## Acceptance criteria

Rules are documented, deterministic, and tested at boundaries, including repeated actions and session restoration.
