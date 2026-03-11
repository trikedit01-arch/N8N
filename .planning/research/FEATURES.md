# Features Research: Content Automation Pipeline

**Domain:** Automated AI video content production
**Researched:** 2026-03-12
**Overall confidence:** MEDIUM-HIGH (core pipeline patterns HIGH; Sandcastles API confirmed but tier-gated, flagged)

---

## Table Stakes

Features that must exist or the system breaks. Missing any of these means the pipeline cannot run hands-free.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Daily schedule trigger | The entire value proposition is autonomous operation on a fixed cadence | Low | n8n Schedule Trigger node; use cron `0 7 * * *` or equivalent. Must be published/active — n8n does not catch up missed runs if instance was down. |
| Sandcastle script generation (x3-5 per run) | Primary content source; no script = no video | Medium | **CRITICAL CONSTRAINT:** API access is Titan tier only ($399-499/month). If user is not on Titan plan, this step requires a UI workaround or plan upgrade. Verify plan before building. |
| ElevenLabs text-to-speech conversion | Converts script to voiceover audio; no audio = no video | Low | Native n8n node exists (`@elevenlabs/n8n-nodes-elevenlabs`, verified by n8n). Concurrent request limit: 2 (Free), 10 (Pro). Plan must support concurrent processing of 3-5 videos. |
| HeyGen video assembly | Assembles audio + avatar/visuals into finished vertical video | Medium | No native n8n node; use HTTP Request with header auth (`X-Api-Key`). Video generation is async — polling loop required. |
| Async polling loop for HeyGen | HeyGen generation is not instant; workflow must wait for completion status | Medium | Pattern: Submit → get video_id → poll status endpoint → detect `completed`/`failed` → proceed. Must cap polling attempts (e.g. 20 iterations with Wait node) to prevent infinite loops. |
| Cloud storage upload (Google Drive / Dropbox) | Terminal step; videos must land somewhere accessible | Low | Native n8n nodes for both Google Drive and Dropbox. Decision: pick one, configure folder structure. |
| Sequential or parallel execution for 3-5 videos per run | Pipeline must process all videos in a run, not just one | Medium | Use Loop Over Items node for sequential, or Split In Batches for controlled parallelism. Fully parallel risks hitting ElevenLabs concurrent request limits. |
| Error handling per video | One failed video must not kill the entire run | Medium | Wrap each video sub-pipeline in a Try/Catch pattern using n8n's Error Trigger or Continue On Fail settings. Remaining videos should complete even if one fails. |
| API credential management | All three APIs (Sandcastle, ElevenLabs, HeyGen) must authenticate correctly | Low | n8n Credentials store for ElevenLabs and HeyGen. Sandcastle API key: confirm header format from their docs before building. |

---

## Differentiators

Features that add meaningful value but are not required for the system to function on day one.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Retry with exponential backoff on API failures | Transient failures (429s, 5xx) recover automatically without human intervention | Medium | n8n has built-in Retry On Fail per node. For smarter backoff: Loop Over Items + Wait node with calculated delay. Especially useful for HeyGen polling where generation can be slow. |
| Execution run log / summary | Know what was produced each day without checking the storage folder | Low-Medium | After each run, write a summary to a Google Sheet or send a Telegram/email notification: run date, videos attempted, videos succeeded, failures. |
| Organised cloud folder structure | Files land in dated subfolders (e.g. `2026-03-12/`) rather than a flat dump | Low | Set node before upload to compute folder name from run date. Prevents clutter within weeks. |
| Dead letter queue for failed videos | Videos that fail after retries are queued for retry in the next run rather than silently dropped | High | Store failed jobs in a Google Sheet or Airtable with status column. Retry workflow checks this table before generating new scripts. Adds resilience but significant complexity. |
| Topic / theme variation control | Scripts are generated across different angles (mindset, discipline, relationships, etc.) rather than repetitive themes | Medium | Requires prompt engineering at the Sandcastle step: pass a rotating theme parameter. Requires knowing Sandcastle's prompt/API schema in detail. |
| Voice consistency across videos | Same ElevenLabs voice ID is always used, keeping brand voice stable | Low | Parameterise voice_id as a workflow variable rather than hardcoding in each node. Easy to change globally. |
| Run duration tracking | Measure how long each full run takes to detect API slowdowns over time | Low | Capture timestamp at workflow start and end; write delta to log sheet. |

---

## Anti-Features (v1)

Things to deliberately not build. Each has a reason.

| Anti-Feature | Why Exclude | What to Do Instead |
|--------------|-------------|-------------------|
| Manual approval step before upload | Defeats the hands-free requirement; any human gate breaks the daily cadence | Build confidence in output quality through prompt engineering, not gates |
| Social media auto-posting | Out of scope per PROJECT.md; adds platform auth complexity, rate limits, and terms-of-service risk | Cloud storage is the terminal step; post manually or add this in v2 |
| Content calendar / editorial planning UI | Dashboard complexity not needed when n8n is the orchestrator | Use a Google Sheet as a lightweight content log if needed |
| A/B testing / performance analytics | No posting = no performance data to measure | Revisit if auto-posting is added later |
| Custom video templates or branding overlays | HeyGen handles visual assembly; adding custom templating requires FFmpeg or a video editing API | Rely on HeyGen avatar + voice for brand consistency in v1 |
| Webhook-based trigger (on-demand generation) | The value is daily autonomous running, not ad-hoc generation | Schedule trigger is simpler and sufficient; add webhook in v2 if needed |
| Multi-voice or multi-avatar support | Adds configuration surface area without clear v1 benefit | Fix one ElevenLabs voice + one HeyGen avatar per run for consistency |
| Self-healing / auto-restart of crashed n8n instance | Ops-level concern outside workflow scope | Use n8n cloud to avoid needing self-managed uptime |

---

## Feature Dependencies

What depends on what. Build in this order.

```
Schedule Trigger
  └── Sandcastle API call (generate script)  ← REQUIRES: Titan plan API access confirmed
        └── ElevenLabs TTS (script → audio)  ← REQUIRES: script text output from Sandcastle
              └── HeyGen video assembly (audio → video)  ← REQUIRES: ElevenLabs audio file URL
                    └── Async polling loop  ← REQUIRES: HeyGen video_id from submission
                          └── Cloud storage upload  ← REQUIRES: completed video download URL from HeyGen
                                └── [OPTIONAL] Run log / notification
```

### Parallel vs Sequential constraint

- ElevenLabs concurrent limits (2-10 depending on plan) constrain parallelism.
- HeyGen also has concurrent generation limits (check plan).
- Recommendation: run videos sequentially (one at a time through the full pipeline) for v1 to avoid rate limit collisions. Switch to parallel with delay batching in v2 if speed matters.

### Error boundary dependency

- Each video must be wrapped in an isolated error boundary. A failure in HeyGen polling for video 2 must not prevent videos 3-5 from attempting.
- Implement with: Continue On Fail on the HeyGen polling sub-section, or break each video into a sub-workflow called via Execute Workflow node.

---

## MVP Recommendation

For a working v1 that delivers the core value (hands-free daily video production):

**Prioritise:**
1. Schedule trigger (daily cron)
2. Sandcastle script generation — verify Titan plan API access first; this is the hardest external dependency
3. ElevenLabs TTS per script
4. HeyGen submission + async polling loop with cap
5. Google Drive upload into dated folder
6. Basic Continue On Fail so one bad video does not kill the run

**Defer to v2:**
- Dead letter queue
- Run summary notifications
- Exponential backoff (Retry On Fail covers 80% of the need in v1)
- Social media posting
- Topic variation control (worth adding early if Sandcastle API supports prompt params)

---

## Critical Risk Flag

**Sandcastle API access is tier-gated at $399-499/month (Titan plan).**

The project assumes Sandcastle API access exists. Confirm the current subscription tier before committing to this architecture. If not on Titan:
- Option A: Upgrade to Titan plan
- Option B: Replace Sandcastle with a direct LLM call (GPT-4o / Claude) for script generation, which has a public API at standard pricing
- Option C: Generate scripts manually and trigger the pipeline via webhook (sacrifices hands-free)

This is the single highest-risk dependency in the entire pipeline. Resolve before building anything else.

---

## Sources

- [n8n ElevenLabs integration](https://n8n.io/integrations/elevenlabs/)
- [ElevenLabs x n8n official integration announcement](https://elevenlabs.io/agents/integrations/n8n)
- [HeyGen + ElevenLabs n8n workflow template](https://n8n.io/workflows/11895-generate-ai-avatar-videos-from-scripts-using-elevenlabs-and-heygen/)
- [HeyGen async polling pattern with n8n](https://n8n.io/workflows/4622-generate-custom-ai-videos-with-digital-avatars-using-heygen-api/)
- [n8n error handling docs](https://docs.n8n.io/flow-logic/error-handling/)
- [n8n API rate limit handling](https://docs.n8n.io/integrations/builtin/rate-limits/)
- [n8n Schedule Trigger node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [n8n batch processing guide](https://logicworkflow.com/blog/n8n-batch-processing/)
- [Advanced retry and delay workflow template](https://n8n.io/workflows/5447-advanced-retry-and-delay-logic/)
- [Sandcastles.ai pricing and Titan API tier](https://www.sandcastles.ai)
- [Fully automated AI video generation n8n template](https://n8n.io/workflows/3442-fully-automated-ai-video-generation-and-multi-platform-publishing/)
