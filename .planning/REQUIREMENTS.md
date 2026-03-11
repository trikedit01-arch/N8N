# Requirements: Personal Brand Content System

**Defined:** 2026-03-12
**Core Value:** The pipeline runs every morning and delivers ready-to-publish lifestyle/motivation videos to Frame.io without any manual steps.

## v1 Requirements

### Pipeline Infrastructure

- [ ] **INFRA-01**: n8n self-hosted instance is configured with filesystem binary data mode to handle audio/video files without memory crashes
- [ ] **INFRA-02**: All API credentials (Claude, ElevenLabs, HeyGen, Frame.io) are stored as n8n credentials and referenced by name (not hardcoded)
- [ ] **INFRA-03**: A daily cron trigger fires the orchestrator workflow once per day at a configured time
- [ ] **INFRA-04**: The pipeline produces 3–5 videos per run using a sequential loop (one video at a time through the full chain)

### Script Generation (Claude API)

- [ ] **SCRIPT-01**: n8n calls the Claude API with a system prompt optimized for short-form lifestyle/motivation video scripts
- [ ] **SCRIPT-02**: Each API call produces one complete script suitable for a 30–90 second video
- [ ] **SCRIPT-03**: Scripts are validated to be within a maximum character/word count before being passed to ElevenLabs (cost control)
- [ ] **SCRIPT-04**: The orchestrator loops over 3–5 script generation calls per run, producing one script per iteration

### Voice Generation (ElevenLabs)

- [ ] **VOICE-01**: n8n calls the ElevenLabs API with each script and receives an MP3 audio file in response
- [ ] **VOICE-02**: The audio binary is renamed and isolated immediately after receipt to prevent property collision in later nodes
- [ ] **VOICE-03**: The MP3 audio file is uploaded to a temporary Google Drive folder so HeyGen can access it via a public URL

### Video Production (HeyGen)

- [ ] **VIDEO-01**: n8n submits a video generation job to the HeyGen API using the audio URL from Google Drive
- [ ] **VIDEO-02**: After submitting, n8n enters a polling loop — checking HeyGen job status every 60 seconds until status is `completed` or `failed`
- [ ] **VIDEO-03**: When HeyGen returns `completed`, n8n downloads the finished MP4 video from the CDN URL
- [ ] **VIDEO-04**: The pipeline processes each video sequentially, not in parallel, to avoid concurrent API rate limit collisions

### Output (Frame.io)

- [ ] **OUTPUT-01**: Each finished MP4 video is uploaded to Frame.io via API
- [ ] **OUTPUT-02**: Videos are organized into a dated folder/project per run (e.g., "2026-03-12") in Frame.io
- [ ] **OUTPUT-03**: Each video is named with a run date and sequence number (e.g., `2026-03-12_video_01.mp4`)

### Error Handling & Monitoring

- [ ] **ERR-01**: Each video is processed in an isolated sub-workflow — a failure in one video does not stop the rest of the run
- [ ] **ERR-02**: If a video step fails, it is retried once before being skipped and logged
- [ ] **ERR-03**: Failed videos are logged with the error reason and script content for later review
- [ ] **ERR-04**: After each run completes, an email summary is sent containing: videos produced, videos failed, any error details
- [ ] **ERR-05**: The HeyGen polling loop has a maximum timeout (e.g., 15 minutes per video) — if exceeded, the video is marked failed and skipped

## v2 Requirements

### Monitoring

- **MON-01**: Watchdog workflow verifies the daily run fired and alerts if it did not
- **MON-02**: Run cost tracking — log estimated API costs per run (ElevenLabs characters used, HeyGen seconds rendered, Claude tokens used)

### Performance

- **PERF-01**: Parallel video processing (requires n8n queue mode + Redis)
- **PERF-02**: Dynamic video count based on remaining API quota/credits

### Content

- **CONT-01**: Topic variation logic — track recently used topics to avoid repetition across runs
- **CONT-02**: Performance-based script optimization — adjust prompts based on which content performs best

## Out of Scope

| Feature | Reason |
|---------|--------|
| Sandcastle integration | Titan plan required ($399-499/mo); Claude API is a simpler, cheaper direct replacement |
| Social media auto-posting | Output to Frame.io for review first; posting is a separate decision/step |
| Parallel video processing | Requires Redis + n8n queue mode; sequential is sufficient for v1 |
| Frame.io review automation | Manual review before publishing is the intended workflow |
| Mobile app or dashboard | n8n UI is sufficient for monitoring |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01 | Phase 1 | Pending |
| INFRA-02 | Phase 1 | Pending |
| INFRA-03 | Phase 1 | Pending |
| INFRA-04 | Phase 1 | Pending |
| SCRIPT-01 | Phase 1 | Pending |
| SCRIPT-02 | Phase 1 | Pending |
| SCRIPT-03 | Phase 2 | Pending |
| SCRIPT-04 | Phase 1 | Pending |
| VOICE-01 | Phase 2 | Pending |
| VOICE-02 | Phase 2 | Pending |
| VOICE-03 | Phase 2 | Pending |
| VIDEO-01 | Phase 3 | Pending |
| VIDEO-02 | Phase 3 | Pending |
| VIDEO-03 | Phase 3 | Pending |
| VIDEO-04 | Phase 3 | Pending |
| OUTPUT-01 | Phase 3 | Pending |
| OUTPUT-02 | Phase 3 | Pending |
| OUTPUT-03 | Phase 3 | Pending |
| ERR-01 | Phase 4 | Pending |
| ERR-02 | Phase 4 | Pending |
| ERR-03 | Phase 4 | Pending |
| ERR-04 | Phase 4 | Pending |
| ERR-05 | Phase 3 | Pending |

**Coverage:**
- v1 requirements: 23 total
- Mapped to phases: 23
- Unmapped: 0

---
*Requirements defined: 2026-03-12*
*Last updated: 2026-03-12 after roadmap creation — traceability confirmed*
