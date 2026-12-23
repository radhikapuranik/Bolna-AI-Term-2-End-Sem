# One-pager: Airtel internet support voice agent

**Name:** Radhika Puranik, Section A
**Agent ID:** 9c65efb4-b28e-4907-828b-f4ead9c4b161
**Call link:** [paste link]

## What it does
Answers "my internet is not working" calls. It verifies the caller, finds the cause and gives one clear next step: an outage time, a data message, a self-fix, a ticket or a person.

## Results
| Measure | Result |
|---|---|
| Tests passed | 21 of 22 run, text chat only |
| Median reply time | [__ s], from Bolna Call History |
| Slowest reply | [__ s], from Bolna Call History |
| Cost per minute | $0.04 (about Rs 3.68), shown in Bolna |

## Business case
| Per call | Amount |
|---|---|
| Human only (low end of Rs 60 to 130) | Rs 60.00 |
| Voice agent: 3 minutes x Rs 3.68 | Rs 11.04 |
| 40% of calls passed to a person | Rs 24.00 |
| **With the agent** | **Rs 35.04** |
| **Saved** | **Rs 24.96** |

Sources: Bolna pricing page; Caller Digital, Aug 2026 (a voice AI vendor). Call length and transfer rate are my estimates.

## What did not work, and what I changed
- It cut 91 off numbers that start with 91. It now removes 91 only when there are 12 digits.
- It said "I'm checking" and went silent. It now calls the next tool before it speaks.
- It dropped digits when reading a number back. Prompt changes were not enough, so I changed the model from Gemma 4 26B to gpt-6-luna at the same price.

## Known limits
- Noise and strong accents can cause mishearing.
- The mock API saves nothing. Real Airtel systems are untested.
