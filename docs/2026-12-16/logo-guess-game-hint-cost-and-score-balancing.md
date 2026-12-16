# Hint Cost and Score Balancing

## Goal
Make hints useful while keeping scoring transparent and consistent across rounds.

## Scoring model
Document the base score, hint deductions, attempt limits, time bonuses if any, and minimum score. Keep scoring rules versioned so a balance change does not unexpectedly alter an active session.

## Hint design
Hints should reveal progressively useful information without exposing the answer immediately. Each hint should have a clear cost and should be shown only once per level unless the design intentionally allows replay.

## Validation
Calculate score changes in the authoritative game logic. Reject duplicate hint requests and attempts to submit negative or out-of-range values. Ensure the UI displays the same scoring explanation as the backend rules.

## Calibration
Review rounds across difficulty bands and compare completion rates, hint usage, and abandonment. Adjust only after collecting enough play data and documenting the rationale.

## Acceptance checks
- Hint deductions are deterministic.
- Repeated requests cannot charge the same hint twice.
- Scores remain within documented bounds.
- Active sessions retain the scoring version with which they started.