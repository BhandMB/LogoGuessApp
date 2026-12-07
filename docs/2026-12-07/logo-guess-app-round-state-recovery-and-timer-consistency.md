# Round-state recovery and timer consistency

## State persistence
Persist the minimum state needed to resume a round safely: round identifier, question identifier, start/deadline data, hint usage, answer status, and score state. Do not trust client-submitted score totals.

## Timer semantics
Use a monotonic timer while active and a clearly defined deadline or remaining-time model for pause/resume. Define behavior when a browser tab is suspended or a device clock changes.

## Recovery
On reload, restore only a valid non-terminal round. A completed or timed-out round must not be reopened to earn points again.

## Consistency
Make answer submission, hint use, timeout, and round completion idempotent. Ignore delayed callbacks belonging to an earlier round.

## Tests
Cover reload, offline recovery, repeated submissions, clock changes, timer boundary, and navigation between rounds.