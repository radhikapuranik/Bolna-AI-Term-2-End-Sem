# Airtel internet support voice agent

Inbound Bolna voice agent for "my internet is not working" calls. It verifies the caller, finds the cause and gives one clear next step. Student case study with a mock API and mock data. Not affiliated with Airtel.

**Call the agent:** https://radhikapuranik.github.io/Bolna-AI-Term-2-End-Sem/

## How it works

```mermaid
flowchart TD
  C[Caller] --> S[Speech to text] --> L[LLM + prompt] --> V[Text to speech] --> C
  L --> A[verify_account]
  A -->|data left is 0| D[Explain, offer a human]
  A -->|data left| O[check_outage]
  O -->|outage| F[Say cause and fix time]
  O -->|no outage| T[run_line_test]
  T -->|fault| X[Self-fix step]
  X -->|still down, clear yes| R[raise_ticket]
  T -->|ok but still down, clear yes| R
  L -->|asks, or fails twice| H[Transfer to a human]
```

## Files

- `index.html`: the call page, using a limited public web key
- `prompt.md`: system prompt
- `verify_account.json`, `check_outage.json`, `run_line_test.json`, `raise_ticket.json`, `transfer_call.json`: one file per tool
- `eval-set.md`: test cases and results
- `one-pager.md`: speed, cost and business case

## Setup

1. In Bolna, open Agent Studio and build an agent from scratch.
2. Paste `prompt.md` as the prompt.
3. In Tools, choose Write manually and paste each of the first four tool files. Replace `<MESA_CLASS_KEY>` with the class key.
4. Add the built-in Transfer Call tool, using `transfer_call.json` and your own phone number.
5. Test in Chat, then Web Call, then a phone call. Transfers only work on a phone call.

## Design choices

- **Cheapest check first:** data, then outage, then line test. The agent stops at the first cause.
- **Clear yes before a ticket:** the only action that changes anything needs consent.
- **One retry, then a person:** if a tool fails, the agent offers one more try or a human. A second failure goes to a human.
- **Facts only from tools:** this prevents invented fix times and ticket IDs.

- **Web and phone handoff:** Bolna cannot transfer a web call, so the agent offers a ticket there and transfers only on phone calls.
- **Two languages:** it follows the caller's last full sentence in English or Hindi.

## AI use

Built with help from Claude, as the exam rules allow.
