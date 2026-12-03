# LogoGuessApp round timer and navigation state

## Objective
Keep timer, score, and round progression consistent when users navigate, refresh, or answer near the deadline.

## State ownership
Use one authoritative round state containing round ID, start time, deadline, answer status, and score-awarded flag. Derive remaining time from the deadline rather than decrementing multiple independent counters that can drift.

## Deadline behavior
Define whether an answer submitted at the exact deadline is accepted, using a consistent server or client timestamp policy appropriate to the app. Once a round expires, late submissions must not change the score.

## Navigation and recovery
Decide whether navigating away pauses the timer or allows it to continue. If progress is persisted, store only the minimum state needed and validate it when restored. A refresh must not award the same answer twice.

## Acceptance checks
- Timer display never becomes negative.
- Expired rounds cannot accept answers.
- Navigating back does not create a second active timer.
- Score increments at most once per round.
- Restored state agrees with the recorded deadline and answer status.

## UX
Show a clear transition between active, answered, and expired states. Avoid multiple overlapping timeout callbacks.
