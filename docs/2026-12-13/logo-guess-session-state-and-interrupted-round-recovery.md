# Logo Guess session state and interrupted round recovery

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Specify which round state is persisted, expiry behavior, safe restoration after app closure, and handling of outdated content-pack versions. Define score integrity rules, duplicate answer submission handling, and tests for interrupted sessions and corrupted saved state.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
