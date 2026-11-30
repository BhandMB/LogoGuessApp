# Logo Guess App Progress Save and Version Migration Tests

## Purpose

Define expected behavior when quiz progress is saved locally and the application later changes its data format. This is a test plan; it does not claim migration support is already present.

## Progress data contract

Document the schema version, completed question identifiers, score, hints used, and any session metadata required to resume. Do not store credentials or unrelated personal data in progress state.

## Migration rules

- Detect the stored schema version before reading progress.
- Migrate known older versions using deterministic transformations.
- Preserve valid progress and discard only fields that are explicitly obsolete.
- Keep a recoverable backup until migration succeeds.
- If data is corrupt or from an unsupported version, show a clear recovery path rather than crashing.

## Test scenarios

- Load progress from the current schema.
- Migrate each supported prior schema version.
- Interrupt migration and verify the next launch can recover safely.
- Load malformed JSON and unknown question identifiers.
- Verify repeated migration does not duplicate score or completed questions.
- Confirm reset removes the intended progress and nothing outside its scope.

## Acceptance criteria

Schema versions and supported migrations are documented, migration is repeatable, and tests cover valid, malformed, interrupted, and unsupported states.
