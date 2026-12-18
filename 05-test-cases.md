# Test cases

Sample case: hernia surgery, 3 days in hospital, estimated bill Rs 1,06,000 (made-up).

| # | What I choose | What should happen (expected) | What I saw (actual) | Pass or fail |
|---|---------------|-------------------------------|---------------------|--------------|
| 1 | Policy is 2 years or more | Surgery shows Likely covered. I may pay Rs 13,000 | | |
| 2 | Policy is less than 2 years | Surgery shows Not covered. I may pay Rs 73,000 | | |
| 3 | I'm not sure | Surgery shows Unclear. Pay shows Rs 13,000 to Rs 73,000 | | |
| 4 | Any choice | Gloves and masks always show Not covered | | |
| 5 | Any choice | Room shows I may pay Rs 9,000 extra | | |

## What confused me or other people
(Write after testing.)

## What I would improve
(Write after testing.)

## Test result 1
I changed the policy age to 3 years and tapped Check my cover.
Expected: Surgery shows Likely covered (waiting period of 2 years is over).
Actual: Surgery shows Unclear or partly covered.
Result: Fail.
Why it may happen: the AI says the exact policy start date is not confirmed.
Improvement idea: add the policy start date as a clear field, so the AI does not have to guess.

## Test result 2 (after the fix)
Change made: added a box "How long have you had this policy?" so the AI does not have to guess the policy age.
I chose: 2 years or more, then tapped Check my cover.
Expected: Surgery shows Likely covered.
Actual: Surgery shows Likely covered.
Result: Pass.
Learning: when the AI lacks a key fact, it plays safe and says Unclear. Asking the user for that fact fixed it.

## Test result 3
I chose: Less than 2 years, then tapped Check my cover.
Expected: Surgery shows Not covered (waiting period not complete).
Actual: Surgery shows Not covered.
Result: Pass.

## Test result 4
I chose: I'm not sure, then tapped Check my cover.
Expected: Surgery shows Unclear (policy age not known, so the app must not guess).
Actual: Surgery shows "Unclear or partly covered".
Result: Pass.

## Summary of testing
- 4 tests done on the AI version.
- 1 problem found (AI said Unclear even when policy age was 3 years) and fixed by adding a policy age box.
- After the fix, all 3 policy-age choices gave the expected result.
- Limit: AI answers can vary, so each test should be repeated a few times before trusting it.
