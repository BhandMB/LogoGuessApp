# Round timer and navigation consistency

## Time model
Use a monotonic elapsed-time source for in-session countdowns rather than relying on wall-clock adjustments. Persist a round deadline or remaining duration according to the intended pause/resume policy.

## State transitions
Define start, pause, resume, answer submission, timeout, reveal, and next-round transitions. Only one terminal outcome may be committed for a round.

## Navigation
Leaving and returning to a round must not accidentally reset the timer or award duplicate points. Ensure delayed callbacks cannot mutate a newer round.

## Verification
Test backgrounding, browser tab suspension, device clock changes, rapid navigation, answer at the timeout boundary, and resume after reload.