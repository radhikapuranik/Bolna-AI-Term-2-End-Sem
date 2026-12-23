# One-pager: Airtel internet support voice agent

**Name:** Radhika Puranik, Section A
**Agent ID:** 9c65efb4-b28e-4907-828b-f4ead9c4b161
**Call link:** https://radhikapuranik.github.io/Bolna-AI-Term-2-End-Sem/
**Pitch deck:** https://claude.ai/artifact/5HhHKfDE4iP56UoYRpP3zm

## What it does
Answers "my internet is not working" calls. It verifies the caller, finds the cause and gives one clear next step: an outage time, a data message, a self-fix, a ticket or a person.

## Results
| Measure | Result |
|---|---|
| Text chat tests passed | 21 of 22 run |
| Phone transfers started | 4 of 4 |
| Median reply time | 1.95 s (one phone call, 5 replies) |
| Slowest reply | 2.8 s (same call) |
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
- It mixed up languages. It now follows the caller's last full sentence.

## Known limits
- Noise and strong accents can cause mishearing.
- Transfers work on phone calls, not web calls. On a web call it offers a ticket instead.
- The caller hears silence while the person's phone rings.
- The slow tool case was not tested.
- The mock API saves nothing. Real Airtel systems are untested.
