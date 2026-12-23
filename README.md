# Acko motor claim voice agent (Mesa case study, mock data)
Not affiliated with Acko. Built on Bolna.

- **[Call the agent](https://ishaanpanchal-svg.github.io/acko-motor-claim-voice-agent/)**
- [Prompt](prompt.md)
- [Tool JSON](tools.json) (class key removed)
- [Test log](test-log.md)
- [One page](one-pager.md)
- [Pitch deck](pitch-deck.pdf)

## Architecture
```mermaid
flowchart LR
  C[Caller] --> S[STT: Deepgram Nova-3] --> L[LLM: gpt-4.1-mini] --> T[TTS: ElevenLabs Turbo v2.5] --> C
  L -->|GET| V[verify_policy]
  L -->|GET| G[get_claim_status]
  L -->|POST| F[file_claim]
  V & G & F --> A[(Mock claim API)]
  L -->|injury, dispute, failed checks| H[Transfer Call: human]
```

## Setup
1. Create a Bolna agent, paste prompt.md.
2. Add each tool in tools.json with the class key, then add Transfer Call.
3. Run the cases in test-log.md.
