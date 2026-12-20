# Hint Reveal and Score Penalty Consistency

## Purpose

Define how hints are revealed and how each hint affects scoring. Specify whether hints are one-time, cumulative, or limited per round and ensure repeated requests cannot apply multiple penalties unintentionally. Keep the scoring calculation deterministic and make the resulting score understandable to the player. Test repeated hint activation, answer submission after hints, refresh recovery, and invalid round state.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
