# Round state recovery and timer consistency

Define which fields survive refresh: round identifier, selected difficulty, hint usage, answer status, score, and remaining time or deadline. Do not persist sensitive or unnecessary data.

Restore only a valid current round. Validate persisted data version and handle corrupt or outdated state with a safe reset path that does not award duplicate points.

Use a monotonic clock during an active session and a documented deadline strategy across reloads. Prevent delayed callbacks from changing a newer round.

Commit a round's terminal result once. Repeated answer or timeout events must not award or subtract points more than once.

Test reload, corrupt storage, version migration, timeout while backgrounded, rapid next-round navigation, and repeated result submission.