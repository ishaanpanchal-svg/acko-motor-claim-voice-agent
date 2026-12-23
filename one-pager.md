# Acko motor claim agent: one page

**Latency per turn (median / worst):** not yet measured, needs voice calls.

**Cost per call:** about Rs 26 (5 min x Rs 5.1, estimate) against Rs 125 for a human.

## Business case (all monthly)
| Input | Value | Basis |
|---|---|---|
| Claim calls | 10,000 | estimate |
| Call length | 5 min | estimate |
| Human cost | Rs 25/min | low end of Rs 25-30, edesy.in vendor blog |
| Agent cost | Rs 5.1/min | Bolna shows $0.06/min; Rs 85/$ is an estimate |
| Handled without a human | 70% | estimate |
| Setup | Rs 2-4 lakh | simple pilot, caller.digital vendor blog |

Today: Rs 12.5 lakh. With agent: Rs 2.55 lakh (agent) + Rs 3.75 lakh (30% to humans) = Rs 6.3 lakh. Saving: Rs 6.2 lakh, payback under 1 month (estimate).

## Known limits
- Ownership check and read-back are enforced by the prompt, not the API.
- Transfer and voice behaviour are untested; text chat cannot place a call.
- Sources are vendor blogs, not insurance-specific data.

Sources: https://edesy.in/blog/ai-vs-human-call-center-cost-comparison-india-2026.md and https://caller.digital/blog/ai-voice-agent-vs-human-india-cost-roi
