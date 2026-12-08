# LogoGuess round recovery and score integrity

Define authoritative state for question, attempts, hints, timer, score, and completion. Prevent stale timers or navigation events from mutating a later round. Version persisted progress and validate it before restoring. Normalize answers consistently without overly broad aliases.

Calculate score changes in one authoritative transition. Test refresh mid-round, rapid navigation, double submission, timer/answer race, corrupted saved state, and repeated hints. Confirm displayed score matches round history and one answer cannot award points twice.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
