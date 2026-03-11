# Research Summary: Personal Brand Content System

**Project:** Personal Brand Content System
**Domain:** Automated AI video content production (n8n pipeline)
**Researched:** 2026-03-12
**Confidence:** MEDIUM-HIGH (n8n patterns HIGH; Sandcastle API LOW — requires verification before build)

---

## Executive Summary

This project is a hands-free daily video production pipeline built in n8n. It generates 3–5 short-form vertical videos per day by chaining three AI APIs: Sandcastle for script generation, ElevenLabs for voiceover audio, and HeyGen for avatar video assembly. The resulting videos are stored in Google Drive. The architecture is well-understood — n8n community templates exist for nearly identical pipelines — and the core n8n patterns (scheduling, looping, async polling, binary file handling) are thoroughly documented with HIGH confidence.

The recommended approach is a two-workflow structure: a thin Orchestrator Workflow that owns the daily schedule and Sandcastle call, and a Video Sub-Workflow that owns the full per-video production chain (audio, video, upload). Videos must be processed sequentially, one at a time, to stay within API concurrency limits and keep memory usage predictable. HeyGen's async rendering requires a wait-and-poll loop — this is the most architecturally sensitive part of the pipeline and must be built correctly from the first phase.

The single highest risk is Sandcastle API access: the API is confirmed to exist but is gated behind a Titan subscription tier ($399–499/month). If the project is not already on that plan, the script generation step requires either a plan upgrade or a replacement with a direct LLM API call (GPT-4o, Claude) as a drop-in substitute. Resolve this before writing a single n8n node. The second risk is n8n Cloud's execution timeout — if using n8n Cloud, the long HeyGen polling loop will hit the default 5-minute node timeout. Self-hosted n8n is the more capable hosting choice for this pipeline and should be the default unless the user has a specific reason to use Cloud.

---

## Key Findings

### Recommended Stack

n8n is the correct orchestration layer. The built-in Schedule Trigger, HTTP Request, Loop Over Items, Wait, and IF nodes cover all pipeline requirements without any custom code. The ElevenLabs official n8n node (`@elevenlabs/n8n-nodes-elevenlabs`) exists as of May 2025 and can be used in place of the generic HTTP Request node for that integration. HeyGen has no native n8n node — HTTP Request is the only path.

Google Drive is the recommended storage destination due to its first-party n8n node and Service Account support (required for unattended headless operation — OAuth2 tokens expire). AWS S3 is the better choice if auto-posting to social platforms is added in a later phase, since most posting tools can ingest S3 URLs directly.

**Core technologies:**
- **n8n Schedule Trigger:** Daily cron at 08:00 — set timezone explicitly at the workflow level, not just instance level
- **n8n HTTP Request node:** Universal connector for Sandcastle and HeyGen; ElevenLabs native node available as alternative
- **n8n Loop Over Items (batch size 1):** Sequential processing of 3–5 scripts — sequential is mandatory, not optional
- **n8n Wait node + polling loop:** Required for HeyGen async video rendering (submit → poll every 60s → detect `completed`)
- **ElevenLabs TTS API:** `POST /v1/text-to-speech/{voice_id}`, model `eleven_turbo_v2_5`, synchronous response
- **HeyGen Video API:** `POST /v2/video/generate` then `GET /v1/video_status.get`, async — 2–5 min per video
- **Google Drive (Service Account):** Native n8n node for upload; use dated folder structure (`/Content Pipeline/YYYY-MM-DD/`)
- **Sandcastle API (Titan tier):** Script batch generation — REQUIRES plan verification before build

### Expected Features

**Must have (table stakes):**
- Daily schedule trigger (cron, publised/active in n8n) — the entire value proposition collapses without autonomous scheduling
- Sandcastle script generation returning 3–5 scripts per run — primary content source
- ElevenLabs TTS conversion per script — audio is a required input for HeyGen
- HeyGen async video assembly with polling loop — no polling = no video URL = silent failure
- Cloud storage upload (Google Drive, dated folders) — terminal output step
- Sequential per-video error isolation — one failed video must not stop the remaining videos
- API credential validation at run start — silent auth failures are a known failure mode

**Should have (differentiators):**
- Organised dated subfolder structure in cloud storage — prevents clutter within weeks
- Retry on Fail (3x, 5s delay) on all HTTP Request nodes — recovers from transient network errors automatically
- Run summary notification (email or Slack) — visibility into what was produced each day
- Script length validation (max 1,500 characters) before ElevenLabs — prevents runaway costs and 422 errors
- Binary data cleanup after each upload — strips binary from memory, keeps run memory flat
- HeyGen credit balance monitoring workflow — prevents silent mid-month pipeline failures

**Defer to v2+:**
- Social media auto-posting — platform auth complexity and ToS risk; cloud storage is the correct v1 terminal step
- Dead letter queue for failed videos — high complexity; Retry on Fail covers 80% of the need
- Topic/theme variation control via Sandcastle prompt params — requires deeper Sandcastle API knowledge
- Webhook-based on-demand trigger — schedule is sufficient for v1
- Parallel video processing — 15–25 minute sequential runs are acceptable; add parallelism only if speed becomes a constraint

### Architecture Approach

The pipeline uses two n8n workflows. The Orchestrator owns the schedule, the Sandcastle batch call, and looping over the resulting scripts. For each script, it calls the Video Sub-Workflow, which owns the full per-video chain: ElevenLabs audio generation, temporary audio upload to Google Drive (required so HeyGen can access the file via URL), HeyGen video submission, polling until completion, video download or URL pass-through, and final cloud storage upload. This split is non-negotiable: it enables isolated retries per video, clean error boundaries, and independent testability of the video chain.

**Major components:**
1. **Orchestrator Workflow** — daily cron trigger, Sandcastle API call, loop over 3–5 scripts, result aggregation, error notification
2. **Video Sub-Workflow** — per-video production chain: ElevenLabs → temp Drive upload → HeyGen submit → polling loop → final Drive upload
3. **ElevenLabs API** — synchronous TTS; returns binary MP3 immediately; binary must be named consistently and uploaded before HeyGen can use it
4. **Google Drive (temporary)** — interim host for ElevenLabs MP3 so HeyGen can read it via URL (HeyGen cannot accept raw binary)
5. **HeyGen API** — async avatar video rendering; requires wait-and-poll with explicit handling of `completed`, `processing`, and `failed` statuses
6. **Google Drive (final)** — long-term video storage in dated subfolders

### Critical Pitfalls

1. **HeyGen async mishandling** — Treating HeyGen as synchronous produces no video, no error, and a misleading "success." Implement the polling loop from day one; retrofitting it is a structural rewrite. Cap polling at 15 attempts (~15 minutes) before routing to error branch.

2. **n8n Cloud execution timeout** — n8n Cloud kills nodes that block longer than 5 minutes. Processing 5 videos sequentially can take 25+ minutes. Either use self-hosted n8n (with `EXECUTIONS_TIMEOUT=3600`) or redesign for HeyGen webhook callbacks. This is a Phase 0 infrastructure decision — the architecture differs based on the choice.

3. **Binary data OOM crashes** — n8n stores binary data in RAM by default. 5 videos at up to 300 MB each = potential 1.5 GB memory spike. On self-hosted: set `N8N_DEFAULT_BINARY_DATA_MODE=filesystem` before running any video. Strip binary properties from items immediately after each cloud upload.

4. **Sandcastle API tier gating** — Sandcastle's API is confirmed but is Titan-plan-only ($399–499/month). If the user is not on Titan, the pipeline requires either a plan upgrade or a replacement with a direct LLM API call. This is the highest-risk dependency. Do not build anything else until this is resolved.

5. **HeyGen cost escalation without safeguards** — Engine IV costs $0.10/second of output video. 5 videos per day at 60 seconds each on Engine IV = $900/month. Enforce a script character limit (1,500 max) and use Engine III during development. Add a weekly credit balance alert before going live.

---

## Implications for Roadmap

### Phase 0: Infrastructure and API Verification

**Rationale:** Three critical decisions must be locked before writing a single n8n node. Getting these wrong causes complete rewrites later.

**Delivers:** A confirmed tech stack with no unknown blockers, correct n8n hosting configuration, and verified API credentials.

**Actions:**
- Confirm Sandcastle plan tier (Titan or not) — if not Titan, substitute LLM API; document the swap decision
- Decide n8n hosting: Cloud (webhook-based architecture required) vs. self-hosted (polling architecture allowed, simpler)
- On self-hosted: configure `N8N_DEFAULT_BINARY_DATA_MODE=filesystem`, `EXECUTIONS_TIMEOUT=3600`, `NODE_OPTIONS=--max-old-space-size=4096`
- Fetch and hardcode HeyGen `avatar_id` and `voice_id` via API (not guessed from dashboard)
- Verify ElevenLabs voice ID is available on the current plan
- Verify HeyGen API credit balance is pre-loaded

**Avoids:** n8n Cloud timeout disaster, OOM crashes, Sandcastle dead-end

---

### Phase 1: Happy Path — Single Video, Manual Trigger

**Rationale:** Prove all three APIs work end-to-end before building any loop or error handling. A single working video with a hardcoded script validates every API credential, binary format, and data flow.

**Delivers:** One manually triggered video production chain: hardcoded script → ElevenLabs audio → temp Drive upload → HeyGen submit + poll → final Drive upload.

**Addresses:** All table stakes features in skeleton form (no looping, no error handling yet)

**Uses:** HTTP Request node (Sandcastle placeholder), ElevenLabs native node or HTTP Request, Wait node + polling loop, Google Drive node

**Avoids:** HeyGen async pitfall (polling loop must be in Phase 1, not added later)

**Research flag:** STANDARD — well-documented n8n patterns, existing community templates for ElevenLabs + HeyGen pipeline

---

### Phase 2: Sub-Workflow Extraction

**Rationale:** The per-video chain must be isolated in its own sub-workflow before adding loops or multiple scripts. This creates the error boundary that prevents one failed video from blocking others.

**Delivers:** A standalone Video Sub-Workflow with a clean input/output contract (`{ script_id, title, script_text }` in, `{ script_id, file_url, status, error? }` out) that can be triggered and tested independently.

**Implements:** The Orchestrator + Sub-Workflow architectural boundary from ARCHITECTURE.md

**Avoids:** No-error-isolation pitfall (Critical Pitfall 5 in PITFALLS.md)

**Research flag:** STANDARD — n8n sub-workflow patterns are well-documented

---

### Phase 3: Orchestrator with Script Loop

**Rationale:** Add the Sandcastle call and Loop Over Items once the sub-workflow is stable. At this point, all 3–5 scripts flow through the full production chain.

**Delivers:** A fully automated pipeline that generates 3–5 videos per run from real Sandcastle scripts (or LLM API substitute), processed sequentially.

**Addresses:** Sequential loop feature, Sandcastle API integration, all table stakes features now complete

**Avoids:** Parallel processing pitfall (batch size 1 throughout), Sandcastle character-limit validation added before ElevenLabs

**Research flag:** NEEDS VERIFICATION — Sandcastle API request format, response schema, and rate limits are not publicly documented. Confirm endpoint and auth with Sandcastle support before building this phase.

---

### Phase 4: Error Hardening and Cost Controls

**Rationale:** The pipeline runs unattended every day. Without explicit failure handling and cost controls, a single bad script or HeyGen failure silently breaks the daily run or accumulates unexpected API charges.

**Delivers:** Production-safe pipeline with retry logic, cost guards, and failure notifications.

**Addresses:** Retry on Fail on all HTTP Request nodes, script length validation (1,500 char max), HeyGen Engine III confirmation, binary data cleanup after uploads, Error Workflow with Slack/email notification, credential validation step at run start

**Avoids:** Cost escalation pitfall, silent credential failure pitfall, binary OOM from accumulated data

**Research flag:** STANDARD — n8n error handling patterns are well-documented

---

### Phase 5: Scheduling, Monitoring, and Go-Live

**Rationale:** Activate the daily cron trigger and verify the first 7 days of production runs before reducing oversight.

**Delivers:** An active, autonomously running pipeline with schedule trigger, watchdog workflow for silent trigger failures, dated folder structure in Drive, and optional run summary notification.

**Addresses:** Schedule trigger activation, timezone verification, watchdog workflow, optional run log to Google Sheet

**Avoids:** Silent schedule trigger failure (n8n Issue 1 from PITFALLS.md), timezone misconfiguration pitfall

**Research flag:** STANDARD — schedule trigger and watchdog patterns are well-documented

---

### Phase Ordering Rationale

- Phase 0 before everything: the hosting decision changes the polling architecture; the Sandcastle plan decision changes the entire script generation node. Neither can be deferred.
- Phase 1 before Phase 2: you cannot extract a sub-workflow cleanly until you know the full happy-path data flow.
- Phase 2 before Phase 3: the loop must call a stable sub-workflow with a defined interface, not an inline chain.
- Phase 4 after Phase 3: error handling is meaningless until there is real API traffic to fail.
- Phase 5 last: do not activate the daily schedule until the pipeline has proven itself with manual test runs.

### Research Flags

Needs deeper research before build:
- **Phase 3 (Sandcastle integration):** API endpoint, auth format, request/response schema, and rate limits are unconfirmed. Contact Sandcastle support directly. If no API exists or Titan plan is not available, document the LLM API substitution decision here.

Phases with standard patterns (skip research-phase):
- **Phase 1:** ElevenLabs + HeyGen + n8n polling patterns are thoroughly documented with community templates proving the exact integration
- **Phase 2:** n8n sub-workflow pattern is official and well-documented
- **Phase 4:** n8n error handling patterns are official and well-documented
- **Phase 5:** Schedule trigger + watchdog is official and community-verified

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All n8n core nodes, ElevenLabs, HeyGen verified against official docs and live community templates |
| Features | MEDIUM-HIGH | Core pipeline features are clear; Sandcastle API features unknown until API schema is confirmed |
| Architecture | HIGH | Orchestrator + Sub-Workflow pattern verified; binary file flow verified; ElevenLabs → Drive → HeyGen URL requirement confirmed |
| Pitfalls | HIGH | All pitfalls sourced from official docs, confirmed GitHub issues, and community reports |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- **Sandcastle API schema:** Request format, response structure, rate limits, and error codes are unknown. Handle by contacting Sandcastle support in Phase 0 or substituting with a documented LLM API.
- **ElevenLabs audio piped directly into HeyGen:** This pattern (skip the intermediate Drive upload) is architecturally complex and unconfirmed as working in n8n. The ARCHITECTURE.md intermediate upload step is the safe path. Do not attempt direct binary piping in Phase 1.
- **HeyGen webhook reliability:** Community reports indicate HeyGen webhooks occasionally miss. Use polling as the primary mechanism and treat webhooks as a future optimization only.
- **n8n Cloud vs. self-hosted:** If the user is on n8n Cloud, the Phase 1 HeyGen polling architecture must be redesigned around webhook callbacks before any build work begins.

---

## Sources

### Primary (HIGH confidence)
- [n8n Schedule Trigger docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [n8n HTTP Request node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- [n8n Sub-Workflows docs](https://docs.n8n.io/flow-logic/subworkflows/)
- [n8n Binary Data docs](https://docs.n8n.io/data/binary-data/)
- [n8n Loop Over Items docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches/)
- [n8n Error Handling docs](https://docs.n8n.io/flow-logic/error-handling/)
- [n8n Google Drive node docs](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googledrive/)
- [ElevenLabs TTS API reference](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)
- [ElevenLabs official n8n node](https://elevenlabs.io/agents/integrations/n8n)
- [HeyGen API quick start](https://docs.heygen.com/docs/quick-start)
- [HeyGen Video Status API](https://docs.heygen.com/reference/video-status)
- [HeyGen API Pricing](https://www.heygen.com/api-pricing)
- [n8n HeyGen workflow template](https://n8n.io/workflows/8622-generate-ai-avatar-videos-from-text-with-heygen-and-upload-to-youtube/)
- [Generate AI avatar videos from scripts — ElevenLabs + HeyGen n8n template](https://n8n.io/workflows/11895-generate-ai-avatar-videos-from-scripts-using-elevenlabs-and-heygen/)

### Secondary (MEDIUM confidence)
- [n8n batch processing guide](https://logicworkflow.com/blog/n8n-batch-processing/)
- [Advanced retry and delay workflow template](https://n8n.io/workflows/5447-advanced-retry-and-delay-logic/)
- [n8n Watchdog Workflow Template](https://n8n.io/workflows/13290-monitor-scheduled-workflow-health-in-n8n-with-automatic-trigger-checks/)
- [n8n community: best practices for structuring workflows](https://community.n8n.io/t/best-practices-for-structuring-n8n-workflows-for-scale-and-long-term-maintainability/248671)

### Tertiary (LOW confidence — requires direct verification)
- [Sandcastles.ai platform](https://www.sandcastles.ai) — API existence confirmed; Titan tier required; endpoint and schema unconfirmed; contact support before building

---

*Research completed: 2026-03-12*
*Ready for roadmap: yes — pending Sandcastle API verification and n8n hosting decision (Phase 0)*
