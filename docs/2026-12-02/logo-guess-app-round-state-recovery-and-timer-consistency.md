# Logo Guess App Round State Recovery and Timer Consistency

## Purpose

Keep score, question progress, hints, and timer behavior consistent across refreshes and temporary interruptions.

## State model

Document the round states, allowed transitions, and terminal outcomes. Persist a schema version and the minimum state needed to resume safely.

## Timer semantics

Define whether time continues while the app is backgrounded, suspended, or offline. Prefer a monotonic elapsed-time source during an active process and a documented timestamp strategy across restarts.

## Recovery

Restore only valid state for the current user and content version. Prevent repeated answer submission or hint consumption after restoration. If state is corrupt, offer a safe restart without inventing a score.

## Verification scenarios

Refresh during a question, background the app, change system time, interrupt persistence, and resume an expired round. Verify timer and score cannot be manipulated by simple wall-clock changes.

## Acceptance criteria

State transitions, timer rules, persistence schema, and recovery behavior are documented and tested.
