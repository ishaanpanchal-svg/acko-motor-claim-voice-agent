# Acko motor claim agent: one page

**Latency per turn (two voice calls, Bolna logs):** model first token 406-415 ms median, 525 ms worst; voice first byte 90 ms median, 134 ms worst; tool API 0.18-0.43 s. Endpointing 400 ms plus 700 ms delay is configured on top. End-to-end delay as heard was not measured.

**Cost per call:** about Rs 26 (5 min x Rs 5.1, estimate) against Rs 125 for a human. Measured: an 80 s web call cost $0.083, a 98 s call $0.11.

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
- Voice was tested with a synthetic caller only. The transfer tool fires but a web call has no phone leg to move.
- Sources are vendor blogs, not insurance-specific data.

Sources: https://edesy.in/blog/ai-vs-human-call-center-cost-comparison-india-2026.md and https://caller.digital/blog/ai-voice-agent-vs-human-india-cost-roi
## Questions a grader may ask
**Why this stack?** One platform for speech, model, voice, tools and transfer. A small model is enough for a fixed flow and keeps replies quick.

**10,000 calls a day?** That is about 35 calls at once on average (10,000 x 5 min / 1,440), perhaps 3 times that at peak (estimate). Needs a higher concurrency limit, a queue for transfers, and rate limits and monitoring on the claim API.

**A provider fails?** Tool failure has a spoken line and a human offer. Speech, model or voice outage has no automatic fallback yet; the pilot needs a phone menu fallback.

**Stopping made-up answers?** Only tool data is spoken, low temperature, no amounts or approvals, claim ownership check. These are prompt rules and can fail; the API should enforce them too.

**How is it evaluated?** The cases in test-log.md (chat) plus scripted voice calls.

**What did not work?** After an injury or failed verification the agent carried on with the claim. A specific "after a transfer" rule fixed it. On voice, a pause split the date of birth and half was dropped; slower endpointing fixed it.

**Buyer, cost, saving?** Head of customer support. About Rs 26 a call; about Rs 6.2 lakh a month saved (estimate).
