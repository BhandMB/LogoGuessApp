# Game Session Expiry and Resume Rules

## Purpose
Define how a player session behaves when the browser closes, the device sleeps, or the player returns after an extended interruption.

## Session data
Persist only the state needed to resume: session identifier, current round, score state, answered-round references, and last activity time. Avoid storing unnecessary personal information.

## Expiry policy
Define an inactivity timeout and an absolute maximum session lifetime. On resume, validate that the session is still active and that the current round has not already been scored. Expired sessions should transition to a clear terminal state.

## Integrity
The server or authoritative application layer should validate score changes and round completion. Do not trust client-submitted totals. Use idempotency keys for answer submission where retries are possible.

## Player experience
Explain when a session can be resumed and when a new game is required. Preserve progress only according to the documented retention policy.

## Acceptance checks
- A round cannot be scored twice after refresh or retry.
- Expired sessions cannot mutate scores.
- Resume restores a consistent round and score state.
- Session expiry behavior is covered by tests.