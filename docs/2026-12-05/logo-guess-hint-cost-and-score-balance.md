# Hint cost and score balance

## Design goals
Hints should help players progress without making scores unpredictable or encouraging accidental purchases or reveals.

## Rule model
Define a fixed base score per correct answer, a time bonus with a documented cap, and explicit costs for each hint tier. A full reveal should either end the round or award no answer points; make this behavior consistent across modes.

## State integrity
Apply each hint cost once per round and make hint actions idempotent. Do not allow negative scores unless a mode explicitly supports them. Persist the round state before navigating away.

## Fairness
Ensure equivalent answers and accepted aliases receive equivalent scoring. Avoid scoring based on client clock values that can be manipulated.

## Test cases
Check hint sequence permutations, repeated taps, timeout boundary, answer submitted after reveal, restart/resume, and score calculations at minimum and maximum values.