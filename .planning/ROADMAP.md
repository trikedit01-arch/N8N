# Roadmap: Personal Brand Content System

## Overview

The pipeline is built in four phases that match the natural dependency chain of the work. Phase 1 proves the full single-video happy path end-to-end with a hardcoded script. Phase 2 adds voice generation: ElevenLabs audio, binary isolation, and the temporary Google Drive upload that HeyGen requires. Phase 3 completes the video chain: HeyGen submission, the async polling loop, MP4 download, and Frame.io delivery. Phase 4 hardens everything for unattended daily operation: sub-workflow isolation, retry-then-skip logic, structured logging, email summary, and the live cron trigger. Each phase gates the next — nothing is built until the layer beneath it is proven working.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation** - n8n infrastructure, all credentials, Claude script generation, single video happy path proven manually
- [ ] **Phase 2: Voice Pipeline** - ElevenLabs integration, audio binary handling, temp Google Drive upload so HeyGen can access audio via URL
- [ ] **Phase 3: Video Pipeline** - HeyGen async submission and polling loop, MP4 download, Frame.io upload with dated folders and named files
- [ ] **Phase 4: Orchestration and Hardening** - Sub-workflow isolation, retry-then-skip, error logging, email summary, live cron trigger

## Phase Details

### Phase 1: Foundation
**Goal**: The n8n instance is correctly configured, all API credentials are verified, and a single Claude-generated script can be produced on demand
**Depends on**: Nothing (first phase)
**Requirements**: INFRA-01, INFRA-02, INFRA-03, INFRA-04, SCRIPT-01, SCRIPT-02, SCRIPT-04
**Success Criteria** (what must be TRUE):
  1. n8n runs with filesystem binary data mode — no in-memory binary crashes on large files
  2. All four API credentials (Claude, ElevenLabs, HeyGen, Frame.io) resolve without auth errors when tested in n8n
  3. Manually triggering the orchestrator workflow produces one Claude-generated script visible in the n8n output panel
  4. The daily cron trigger is configured with the correct timezone and fires at the intended time
  5. A loop structure exists that iterates over a configurable number of script slots (3–5) sequentially, one at a time
**Plans**: TBD

### Phase 2: Voice Pipeline
**Goal**: Each script is converted to an MP3 audio file by ElevenLabs and stored in a temporary Google Drive folder with a shareable URL that HeyGen can consume
**Depends on**: Phase 1
**Requirements**: SCRIPT-03, VOICE-01, VOICE-02, VOICE-03
**Success Criteria** (what must be TRUE):
  1. A script that exceeds the character limit is rejected before reaching ElevenLabs — the node stops with a clear validation message
  2. ElevenLabs returns an MP3 binary for a valid script and n8n stores it without property collision errors
  3. The MP3 is uploaded to the designated temp Google Drive folder and a public URL is available in the workflow data for the next step
**Plans**: TBD

### Phase 3: Video Pipeline
**Goal**: A complete video is produced from a Google Drive audio URL, polled to completion, downloaded as MP4, and uploaded to a dated Frame.io folder
**Depends on**: Phase 2
**Requirements**: VIDEO-01, VIDEO-02, VIDEO-03, VIDEO-04, OUTPUT-01, OUTPUT-02, OUTPUT-03, ERR-05
**Success Criteria** (what must be TRUE):
  1. A HeyGen job is submitted with the audio URL and a video ID is returned — the workflow does not proceed until it has the ID
  2. The polling loop checks job status every 60 seconds and exits correctly on both `completed` and `failed` statuses — it never runs indefinitely
  3. If polling exceeds the timeout limit (15 minutes), the video is marked failed and the workflow continues to the next video without hanging
  4. A completed video is downloaded as an MP4 and uploaded to Frame.io in a dated folder (e.g., `2026-03-12`) with a sequenced filename (e.g., `2026-03-12_video_01.mp4`)
**Plans**: TBD

### Phase 4: Orchestration and Hardening
**Goal**: The full 3–5 video pipeline runs unattended daily — one video failure does not stop others, all failures are logged, and an email summary is delivered after each run
**Depends on**: Phase 3
**Requirements**: ERR-01, ERR-02, ERR-03, ERR-04
**Success Criteria** (what must be TRUE):
  1. Injecting a deliberate failure into one video slot (e.g., bad script) causes that video to be skipped while the remaining videos complete normally
  2. A failed video step is retried once automatically before being logged and skipped — the retry is observable in the n8n execution log
  3. After a run with at least one failure, a log entry exists containing the error reason and the script content that caused it
  4. An email arrives after each run with a count of videos produced, videos failed, and any error details — the email arrives even when all videos succeed
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/TBD | Not started | - |
| 2. Voice Pipeline | 0/TBD | Not started | - |
| 3. Video Pipeline | 0/TBD | Not started | - |
| 4. Orchestration and Hardening | 0/TBD | Not started | - |
