# Logo Guess Round Restart and Timer Reset

## Purpose
QA reference for restarting a round; not evidence that every timer control is implemented.

## Restart invariants
Reset current question input, hint usage, round score, and timer to documented initial values. Do not erase completed-game high scores or persistent settings unless the user chooses a full reset.

## Timer behavior
Only one timer controls a round. Pause stops countdown; resume continues from remaining time. Restart invalidates prior callbacks so an old timer cannot update the new round.

## Tests
Restart during play and pause, start after timeout, rapidly restart, navigate away and back if supported, and verify score and answer state match the displayed question.