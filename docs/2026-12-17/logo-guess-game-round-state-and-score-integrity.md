# Game Round State and Score Integrity

## Purpose

Define a deterministic round lifecycle for the logo guessing game: ready, active, answered, revealed, and completed. Validate answers against normalized accepted aliases, but ensure a round can award points only once. The server or trusted game-state layer should own authoritative scoring if scores are persisted remotely. Refreshing or resubmitting a completed round must not duplicate rewards. Define hint penalties and timeout behaviour explicitly. Test repeated submissions, case and whitespace normalization, invalid round identifiers, refresh recovery, and score consistency across a full session.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
