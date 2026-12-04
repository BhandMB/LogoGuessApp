# LogoGuessApp hint cost and score balance

## Objective
Make hint usage understandable and keep scoring consistent across rounds.

## Scoring model
Document the starting score, hint deductions, time bonus if any, and minimum score. Define whether deductions are applied immediately or only when the answer is submitted. Ensure all score calculations use integer or fixed-precision values as appropriate.

## Hint rules
Each hint should have a clear cost and reveal a defined amount of information. Prevent repeated requests from charging multiple times for the same hint. Store hint usage against the round state.

## Balance review
Compare expected difficulty and hint value across question categories. Avoid making one category disproportionately costly due to inconsistent hint wording or reveal order.

## Acceptance checks
- Repeating an already-used hint does not double-charge.
- Score cannot become invalid or exceed documented bounds.
- Refresh and navigation preserve the correct hint state.
- The final score can be reconstructed from round events.
- UI labels explain the cost before a hint is selected.
