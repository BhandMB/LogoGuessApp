# Hint cost, scoring, and reveal rules

## Rules to define
Document the score awarded for a correct answer, the cost of each hint, whether score can fall below zero, and whether revealing the answer ends the round. Define whether hints can be requested repeatedly.

## State integrity
Apply hint costs and score changes once per accepted action. Prevent a rapid double-click or timer race from charging twice. Keep answer reveal and round completion transitions deterministic.

## User experience
Show the cost before the user confirms a hint. Keep hint text accessible and avoid revealing more information than the selected hint level permits.

## Tests
First hint, repeated hint, insufficient score, answer after hint, reveal answer, simultaneous timer expiry, restart, and persisted round recovery. Assert score and state transitions after duplicate submissions.
