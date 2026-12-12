# Logo Guess score persistence and replay protection

**Date:** 2026-12-12  
**Document type:** Engineering design and review note

## Objective

Design score submission rules that validate round identity, answer correctness, attempt limits, and server-authoritative scoring where applicable. Cover duplicate submission protection, replay attacks, client tampering, and tests for score consistency.

## Engineering review checklist

- [ ] Validate assumptions against the repository's actual implementation and data model.
- [ ] Identify security, privacy, authorization, and operational failure modes.
- [ ] Define automated tests for expected, boundary, concurrent, and unauthorized behavior.
- [ ] Document observability, recovery, and rollback expectations where relevant.
- [ ] Keep implementation status explicit; do not describe a proposal as an existing feature.

## Scope and status

This file records design guidance for future implementation and review. It does not claim that the described controls or capabilities are currently implemented or deployed.
