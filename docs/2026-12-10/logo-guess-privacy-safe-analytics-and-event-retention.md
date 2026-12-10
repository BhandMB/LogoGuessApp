# LogoGuess privacy-safe analytics and event retention

## Event minimization
Collect only events needed to understand gameplay and reliability, such as round start, completion, hint use, and error category. Avoid collecting free-text answers or identifiers that can directly identify a player unless a clear product need and consent basis exist.

## Retention and access
Define retention periods, aggregation, deletion, and access controls. Keep analytics separate from authentication secrets and operational logs. Document whether data is local-only or transmitted to a service; do not imply privacy properties that have not been implemented.

## Verification
Inspect emitted event payloads, test opt-out behavior if offered, verify retention cleanup, and ensure analytics failure does not block gameplay.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
