# claim-shield

# Claim Shield

**Find out what you'll pay before the hospital tells you.**

A BA project on a real problem: families often learn only at discharge that their health insurance does not cover everything.

## The problem
Families don't know what their policy covers, so they find out late and may pay more than they expected. See 01-problem.md.

## My solution
A website where the user enters policy rules and a hospital estimate. AI marks each bill item as Covered, Not covered or Unclear, shows the policy line behind it, and lists questions to ask the insurer.

The AI never approves a claim. If it is unsure, it says Unclear.

## Website demo
(Add the link or screen recording here. See below.)

## What is in this folder
| File | What it is |
|------|-----------|
| 01-problem.md | The problem, who faces it, what they need |
| 02-user-stories.md | What users want, with "done when" conditions |
| 03-business-rules.md | Rules the website must follow |
| 04-process-flow.md | Process today vs with Claim Shield |
| 05-test-cases.md | 4 tests, 1 problem found and fixed |
| 06-plan-and-raci.md | Stages, gates, RACI and risks |

## Key finding
In testing, the AI said Unclear even when the policy was 3 years old. I fixed it by adding a "How long have you had this policy?" box. After that, all 3 choices gave the expected result.

## Limits
- Sample rules and made-up data only. Real policies are different.
- AI answers can vary, so tests should be repeated.
- This is a student project, not insurance advice.

## What I would do next
- Ask 3 to 5 people about their insurance surprises
- Test more cases (different surgeries, room limits)
- Try uploading policy PDFs

Made by: (your name)
