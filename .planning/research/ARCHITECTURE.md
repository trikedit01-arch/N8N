# Architecture Research: n8n Content Pipeline

**Project:** Personal Brand Content System
**Researched:** 2026-03-12
**Overall confidence:** HIGH (all patterns verified against official n8n docs and live community templates)

---

## System Overview

```
TRIGGER (Cron — daily)
       |
       v
[Orchestrator Workflow]
       |
       v
  Sandcastle API
  (batch: 3–5 scripts)
       |
       v (one item per script)
[Loop: For Each Script]
       |
       +--> [Video Sub-Workflow]
              |
              +--> ElevenLabs API  -->  binary audio (.mp3)
              |
              +--> HeyGen API      -->  poll until complete  -->  video URL
              |
              +--> Cloud Storage   -->  upload + return file link
       |
       v
[Done — all videos uploaded]
```

The pipeline has two layers: a thin **Orchestrator Workflow** that owns the schedule, the Sandcastle call, and loop control; and a **Video Sub-Workflow** that owns the per-video production chain (audio → video → upload). This boundary is the most important architectural decision.

---

## Data Flow

### Step 1: Script Generation (Orchestrator)

```
Cron Trigger
  --> HTTP Request: POST /sandcastle/generate
        body: { count: 5, niche: "lifestyle/motivation", format: "vertical" }
  --> Returns: array of 5 script objects
        [
          { id: "abc1", title: "...", script: "...", hook: "..." },
          { id: "abc2", ... },
          ...
        ]
```

All 5 scripts arrive as n8n items. The Orchestrator passes each item individually into the sub-workflow.

### Step 2: Audio Generation (Sub-Workflow, per script)

```
Input item: { id, title, script }

  --> HTTP Request: POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
        headers: { xi-api-key: {{$credentials}} }
        body:    { text: {{script}}, voice_settings: { stability, similarity_boost } }
        response_type: Binary (audio/mpeg)

  --> Binary node output: { binary: { data: <mp3 buffer> } }
```

ElevenLabs TTS is synchronous for standard requests (response is the audio file). No polling needed. Result is raw binary MP3 data attached to the n8n item.

### Step 3: Video Assembly (Sub-Workflow, per script)

HeyGen is asynchronous. The pattern is: submit → poll → download.

```
Phase A — Submit job
  --> HTTP Request: POST https://api.heygen.com/v2/video/generate
        headers: { X-Api-Key: {{$credentials}} }
        body: {
          video_inputs: [{
            character: { type: "avatar", avatar_id: "{{avatar_id}}" },
            voice:     { type: "audio", audio_url: "{{temp_audio_url}}" }
          }],
          dimension: { width: 1080, height: 1920 }
        }
        returns: { video_id: "xyz..." }

Phase B — Poll until complete (Loop node + Wait node)
  --> HTTP Request: GET https://api.heygen.com/v1/video_status.get?video_id={{video_id}}
        returns: { status: "processing" | "completed" | "failed", video_url: "..." }
  --> IF status == "processing": Wait 10–30 sec (exponential backoff) --> loop back
  --> IF status == "completed":  proceed with video_url
  --> IF status == "failed":     route to error handler

Phase C — Download video (optional, for upload)
  --> HTTP Request: GET {{video_url}}
        response_type: Binary
```

Note on the audio URL for HeyGen: HeyGen's API expects the audio as a public URL, not raw binary. The binary MP3 from ElevenLabs must be uploaded to temporary storage (e.g., a pre-signed S3 URL or a Google Drive link) before HeyGen can consume it. This is a forced intermediate step.

### Step 4: Cloud Storage Upload (Sub-Workflow, per script)

```
Input: binary video file + metadata (title, script_id)

  --> Google Drive node (or Dropbox / S3 HTTP Request):
        Upload binary data to /PersonalBrand/Videos/YYYY-MM-DD/
        Filename: {{script_id}}_{{title_slug}}.mp4

  --> Returns: { file_url: "...", file_id: "..." }
  --> Sub-workflow outputs: { script_id, title, file_url, status: "done" }
```

---

## Workflow Structure

**Recommendation: Two workflows — one Orchestrator, one Video Sub-Workflow.**

Do not build this as a single monolithic workflow. The reasons are practical:

| Concern | Monolithic | Orchestrator + Sub-Workflow |
|---------|-----------|----------------------------|
| Debugging a failed video | Re-run entire pipeline | Re-run sub-workflow for that item only |
| Testing audio step alone | Impossible without running full flow | Run sub-workflow with fixture data |
| Reusing video pipeline for other triggers | Cannot | Yes — call the same sub-workflow |
| Readability | One giant canvas | Two focused canvases |
| Sub-workflow executions vs plan limits | N/A | Sub-workflow calls do not count against n8n plan execution limits |

**Orchestrator Workflow responsibilities:**
- Cron trigger (daily schedule)
- Sandcastle API call (returns 3–5 scripts)
- Loop over scripts, calling the Video Sub-Workflow once per item
- Aggregate results and send a summary notification (optional)
- Attach an Error Workflow for run-level failures

**Video Sub-Workflow responsibilities:**
- Accept one script item as input
- ElevenLabs call (audio)
- Temporary audio upload (so HeyGen can read it)
- HeyGen submission + polling loop
- Cloud storage upload
- Return { script_id, file_url, status } to Orchestrator

---

## Parallel Processing

### How n8n handles multiple items

When a node produces multiple output items (e.g., Sandcastle returns 5 scripts), subsequent nodes process them one at a time by default in n8n. The Execute Sub-Workflow node with "Run once for each item" mode will call the sub-workflow for each script sequentially.

### Sequential is acceptable for 3–5 videos

For this project's scale, sequential processing is the correct starting architecture:
- Each video takes 2–5 minutes to generate (ElevenLabs ~10 sec, HeyGen 1–4 min)
- 5 sequential videos = ~15–25 minutes total
- Daily schedule has no time pressure — the run just needs to complete before the next day

Sequential is also simpler, easier to debug, and avoids API rate-limit collisions across services.

### If true parallelism is needed later

n8n does not natively execute multiple sub-workflow calls in parallel from a single workflow — they run one after another. To achieve parallel execution:

Option A — n8n Queue Mode (self-hosted): Configure multiple worker processes. n8n will distribute executions across workers. This requires Docker + Redis setup.

Option B — Multiple Cron triggers staggered by offset: One trigger per video slot, each fires 5 minutes apart, each calls the sub-workflow directly. Crude but effective.

Option C — Webhook-triggered sub-workflows: The Orchestrator fires N webhook calls to the sub-workflow simultaneously (non-blocking HTTP requests). The sub-workflows execute independently and upload results. This is the most production-grade approach but adds coordination complexity.

**Start with sequential. Move to parallel only if 25-minute run time becomes a problem.**

---

## Error Handling

### Layer 1: Node-level retry (built-in)

Every HTTP Request node has "Retry on Fail" settings. Configure:
- ElevenLabs API call: 3 retries, 5-second wait
- HeyGen submit call: 3 retries, 5-second wait
- Cloud storage upload: 3 retries, 10-second wait

This handles transient network errors and momentary API unavailability automatically.

### Layer 2: HeyGen polling failure branch

The polling loop must explicitly handle the `failed` status from HeyGen:

```
HeyGen Status Check
  --> Switch node:
        "completed" --> proceed to upload
        "processing" --> Wait + loop back
        "failed"    --> Error item (log video_id + error reason, skip to next)
```

Routing a failed video to an "error item" path allows the remaining videos to continue processing. The failed video's metadata is collected and included in the final summary.

### Layer 3: Sub-workflow error isolation

Because each video runs in its own sub-workflow call, a fatal failure in one video does not crash the Orchestrator or affect the other videos. The Orchestrator receives an error response from that sub-workflow call and can handle it with an IF node:

```
Execute Sub-Workflow
  --> IF {{ $json.error }} exists:
        True  --> log error item, continue loop
        False --> add to success array, continue loop
```

### Layer 4: Workflow-level Error Workflow

Set a dedicated Error Workflow in the Orchestrator's settings. This workflow:
- Triggers if the Orchestrator itself crashes (not a sub-workflow failure)
- Sends a notification (email or Slack) with the error details
- Logs the failure with execution ID for manual retry

### Failure recovery summary

| Failure Type | Behavior |
|---|---|
| ElevenLabs transient error | Auto-retry 3x with 5s delay |
| HeyGen submission error | Auto-retry 3x with 5s delay |
| HeyGen video render failure | Skip that video, log error, continue to next |
| Cloud storage upload error | Auto-retry 3x with 10s delay |
| Sub-workflow total crash | Orchestrator catches error, continues remaining videos |
| Orchestrator crash | Error Workflow sends alert |

---

## Binary File Handling

### The challenge

Binary data (audio files, video files) is not JSON. n8n stores it separately from the item's JSON fields under a `binary` key. Several nodes strip binary data unless explicitly configured to pass it through.

### ElevenLabs audio output

Configure the HTTP Request node calling ElevenLabs with:
- Response Format: **File**
- Put Output in Field: `audio` (or any consistent name)

The binary MP3 attaches to the item as `{{ $binary.audio }}`.

### Passing binary between nodes

If a Set or Edit Fields node is used between the ElevenLabs call and the upload, binary data will be dropped. Workarounds:
1. Avoid Set nodes when binary is in-flight — use direct node-to-node connections.
2. Use the Code node to re-attach binary: `this.helpers.prepareBinaryData()`.
3. Use the newer "Edit Fields" node (n8n recent versions) which now supports referencing binary from prior nodes via expression.

### HeyGen audio URL requirement

HeyGen's video generation API requires the audio as a publicly accessible URL, not raw binary. This means the MP3 from ElevenLabs must be uploaded to a temporary location before calling HeyGen.

Recommended approach:
1. After ElevenLabs: upload binary audio to Google Drive (or S3 with pre-signed URL)
2. Get the shareable URL for that uploaded file
3. Pass the URL to HeyGen's API call

This introduces one extra node but is mandatory — HeyGen cannot accept binary directly.

### Video download and upload

HeyGen returns a `video_url` on completion. Options:
- Download the binary video via HTTP Request (File response type) then upload to cloud storage.
- Pass the `video_url` directly to a cloud storage node that can ingest from URL (Google Drive "Upload from URL" capability or similar). This avoids holding the binary in n8n memory and is preferred for large files.

---

## Build Order

Build in this sequence — each phase unblocks the next and can be tested independently:

### Phase 1: Proof of concept — single video, manual trigger

Goal: Prove all three APIs work end-to-end in sequence.

- Manual trigger with a hardcoded test script
- ElevenLabs HTTP Request node (verify audio binary returned)
- Upload audio to Google Drive (verify URL is accessible)
- HeyGen submit + status check (verify video renders)
- Download/store final video to Google Drive
- Validate each API credential and response schema

This phase has no looping, no error handling, no sub-workflows. It is the "happy path" skeleton.

### Phase 2: Sub-workflow extraction

Goal: Move the per-video chain into a sub-workflow with clean input/output contract.

- Create Video Sub-Workflow with Execute Sub-Workflow Trigger
- Define input schema: `{ script_id, title, script_text }`
- Define output schema: `{ script_id, file_url, status, error? }`
- Replace the Phase 1 manual chain with a sub-workflow call
- Test the sub-workflow in isolation with fixture data

### Phase 3: HeyGen polling loop

Goal: Replace the single HeyGen status check with a reliable polling loop.

- Add Loop node + Wait node inside the sub-workflow
- Implement Switch on status: completed / processing / failed
- Add exponential backoff logic (Wait duration increases with each loop)
- Test with real HeyGen jobs that take varying render times

### Phase 4: Orchestrator with Sandcastle + loop

Goal: Connect the real script source and run all 5 videos.

- Build Orchestrator Workflow
- Add Cron trigger (daily, morning)
- Add Sandcastle API call (returns 3–5 scripts)
- Loop through scripts, calling Video Sub-Workflow once per item
- Collect results, log summary

### Phase 5: Error handling hardening

Goal: Make the pipeline production-safe.

- Add Retry on Fail to all HTTP Request nodes
- Add error branch for HeyGen `failed` status
- Add Orchestrator error isolation (IF on sub-workflow error output)
- Set up Error Workflow with notification
- Run deliberate failure tests (wrong API key, bad script, simulate HeyGen failure)

### Phase 6: Scheduling and monitoring

Goal: Set it and forget it.

- Activate Cron trigger
- Verify executions appear in n8n execution history
- Confirm cloud storage folder is populated daily
- Optional: send daily summary email/Slack with video count + any failures

---

## Component Boundaries Summary

| Component | Owns | Communicates With |
|---|---|---|
| Orchestrator Workflow | Schedule, Sandcastle call, loop over scripts, result aggregation | Sandcastle API, Video Sub-Workflow |
| Video Sub-Workflow | Per-video production chain | ElevenLabs API, Google Drive (temp), HeyGen API, Cloud Storage |
| ElevenLabs API | Text-to-speech conversion | Called by Video Sub-Workflow |
| Google Drive (temp) | Interim audio hosting so HeyGen can read it | Video Sub-Workflow uploads to it; HeyGen reads from it |
| HeyGen API | Avatar video rendering | Called by Video Sub-Workflow with audio URL |
| Cloud Storage (final) | Long-term video storage | Video Sub-Workflow uploads final MP4 |

---

## Sources

- [n8n Sub-workflows Official Docs](https://docs.n8n.io/flow-logic/subworkflows/) — HIGH confidence
- [n8n Execute Sub-Workflow Node Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow/) — HIGH confidence
- [n8n Binary Data Docs](https://docs.n8n.io/data/binary-data/) — HIGH confidence
- [n8n Error Handling Docs](https://docs.n8n.io/flow-logic/error-handling/) — HIGH confidence
- [n8n Loop Over Items (Split in Batches) Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches/) — HIGH confidence
- [Generate AI avatar videos from scripts using ElevenLabs and HeyGen — n8n template](https://n8n.io/workflows/11895-generate-ai-avatar-videos-from-scripts-using-elevenlabs-and-heygen/) — HIGH confidence (live community template proving the exact pipeline)
- [HeyGen + n8n: Automated news video generation template](https://n8n.io/workflows/10158-automated-news-video-generation-with-heygen-ai-apify-and-gpt-41-mini/) — HIGH confidence
- [ElevenLabs Webhooks Docs](https://elevenlabs.io/docs/overview/administration/webhooks) — HIGH confidence
- [n8n Auto-Retry Engine Template](https://n8n.io/workflows/3144-auto-retry-engine-error-recovery-workflow/) — MEDIUM confidence
- [Best practices for structuring n8n workflows — n8n Community](https://community.n8n.io/t/best-practices-for-structuring-n8n-workflows-for-scale-and-long-term-maintainability/248671) — MEDIUM confidence
