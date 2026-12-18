# Plan and RACI

This is a student project. In a real company these would be different people.

## Stages of the project
| Stage | What I did | Output |
|-------|-----------|--------|
| Discover | Found the problem: families learn too late what insurance does not cover | 01-problem.md |
| Define | Wrote user stories and rules | 02-user-stories.md, 03-business-rules.md |
| Design and build | Drew flows and built the website | 04-process-flow.md, website |
| Integrate and evaluate | Tested 4 cases, found 1 problem, fixed it | 05-test-cases.md |
| Deploy | Not done. Needs real insurer and hospital data | |
| Measure | Not done. Would need real users | |

## Gates (go, pivot or stop)
- After Discover: Is this a real problem? Evidence: family stories (I will ask 3 people).
- After Evaluate: Is it good enough to show people? Evidence: 4 tests, all passed after one fix.
- Stop condition: if the AI marks items Covered when the policy says Not covered, stop and fix before showing anyone.

## RACI
R = does the work, A = approves (one per row), C = asked for input, I = kept informed.

| Activity | Me (BA) | Sir (sponsor) | Insurance expert | AI developer | Privacy check |
|----------|---------|---------------|------------------|--------------|---------------|
| Write problem and user stories | A/R | I | C | I | I |
| Write business rules | R | I | A | C | C |
| Build the website | C | I | I | A/R | C |
| Test the website | A/R | I | C | C | I |
| Check privacy (made-up data only) | R | I | I | C | A |
| Decide to show or pilot | R | A | C | C | C |

## Risks
- AI may say "covered" when it is not. Rule: if unsure, say Unclear.
- Real personal or medical data must never be used. Only made-up data.
- The website never approves claims. Only the insurer decides.
