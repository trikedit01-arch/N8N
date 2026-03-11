# Personal Brand Content System

## What This Is

A fully automated n8n workflow pipeline that produces 3–5 lifestyle/motivation personal brand videos daily — hands-free. The system calls Sandcastle to generate scripts, ElevenLabs to generate voiceovers, and Frame/HeyGen to assemble finished vertical videos, then stores them in the cloud.

## Core Value

The pipeline runs every morning and delivers ready-to-publish videos without any manual steps — consistency and volume without effort.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] n8n workflow triggers on a daily schedule
- [ ] Sandcastle API is called to generate 3–5 scripts per run
- [ ] ElevenLabs API converts each script to a voiceover audio file
- [ ] Frame/HeyGen API assembles each audio into a finished vertical video
- [ ] Finished videos are uploaded to cloud storage automatically
- [ ] Pipeline handles 3–5 videos per run end-to-end with no manual intervention

### Out of Scope

- Manual review/approval steps — fully automated, no human in the loop
- Social media auto-posting — storing to cloud is the terminal step for now
- OpenAI/Claude script generation — Sandcastle handles idea + script creation
- Mobile app or dashboard — n8n is the orchestrator

## Context

- Platform: n8n (self-hosted or cloud) as the workflow orchestrator
- Tools with API access: Sandcastle, ElevenLabs, Frame/HeyGen
- Content niche: Lifestyle / motivation personal brand
- Output format: Vertical videos (short-form, TikTok/Reels style)
- Output destination: Cloud storage (Google Drive, Dropbox, or similar)
- Volume target: 3–5 videos per daily run

## Constraints

- **API**: Sandcastle, ElevenLabs, and Frame/HeyGen must all have working API credentials configured in n8n
- **Automation**: No manual steps — if a step requires human input, it needs to be redesigned
- **Format**: Output must be vertical video format suitable for short-form social

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Sandcastle for ideas + scripts | User has API access; handles full script creation | — Pending |
| ElevenLabs for voice | User has API access; industry-standard voice quality | — Pending |
| Frame/HeyGen for video | User has API access; supports avatar/visual + audio assembly | — Pending |
| Cloud storage as output | Flexible landing zone before deciding on posting strategy | — Pending |
| n8n as orchestrator | User's chosen automation platform | — Pending |

---
*Last updated: 2026-03-12 after initialization*
