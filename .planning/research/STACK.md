# Stack Research: n8n Content Automation

**Project:** Personal Brand Content System
**Researched:** 2026-03-12
**Overall Confidence:** MEDIUM-HIGH (n8n patterns HIGH; Sandcastle API LOW due to no confirmed public API)

---

## n8n Core Nodes

### Trigger

**Use: Schedule Trigger node** (not the legacy Cron node).

The Schedule Trigger is the current first-party node for time-based triggers in n8n. Configure it with "Days" interval = 1 and a specific time of day (e.g. 08:00). This gives you a clean GUI without needing raw cron syntax, but you can also enter a custom cron expression (`0 8 * * *`) if you need precision.

Critical operational note: the workflow must be **saved and published** (activated) for the schedule to fire. If the n8n instance is down when the trigger fires, that run is skipped — n8n has no built-in catch-up. For a daily content pipeline this is acceptable; the next morning's run will execute normally.

Timezone: Set `GENERIC_TIMEZONE` in your n8n environment variables (self-hosted) or configure it per-workflow. Mismatched timezones are a common cause of unexpected trigger timing.

**Do not use:** The Webhook node as the primary trigger for daily runs. Webhooks are event-driven, not schedule-driven. They belong downstream in the async polling pattern (see below), not at the entry point.

---

### Looping Over 3–5 Videos

**Use: Loop Over Items (Split in Batches) node**, batch size 1.

The pipeline generates multiple scripts from one Sandcastle call, then must process each script through ElevenLabs and HeyGen independently. The correct pattern is:

1. Sandcastle call returns an array of 3–5 scripts.
2. Loop Over Items node iterates over each script one at a time.
3. ElevenLabs and HeyGen nodes run inside the loop body.
4. Loop Done output connects to any final cleanup or notification step.

Batch size 1 is correct here because HeyGen video generation is async and can take minutes per video. You do not want 5 concurrent HeyGen jobs running simultaneously — this risks hitting concurrent request limits and makes error attribution harder.

**Do not use:** Processing all items in parallel at the HeyGen stage. n8n's default multi-item processing looks attractive but the async wait-and-poll pattern for HeyGen only works cleanly when items are processed sequentially.

---

### HTTP Request Node

**Use: HTTP Request node** for all three API integrations (Sandcastle, ElevenLabs, HeyGen).

This is n8n's universal API connector. It handles all HTTP methods, arbitrary headers, JSON bodies, binary response parsing, and all authentication schemes (API key in header, Bearer token, Basic Auth). All three services in this pipeline use API-key-in-header authentication, which the HTTP Request node handles natively.

ElevenLabs also has an official community node (`@elevenlabs/n8n-nodes-elevenlabs`) verified by n8n as of May 2025. Use it if you want a pre-built UI; fall back to HTTP Request if you need response format control or if the node version lags behind the API.

HeyGen has **no official n8n node**. HTTP Request is the only option.

---

### Async Handling (Wait + Poll)

**Use: Wait node** configured to "After Time Interval" for HeyGen polling.

HeyGen video generation is asynchronous. After submitting a video job, the API returns a `video_id` immediately, but the video takes minutes to render. The correct n8n pattern is:

```
POST to HeyGen → extract video_id → Wait node (60s interval)
→ GET video status → IF "completed" → continue / ELSE → loop back to Wait
```

This is the **wait-and-poll loop** pattern, using:
- Wait node set to 60-second time interval
- HTTP Request node to GET `https://api.heygen.com/v1/video_status.get?video_id={{video_id}}`
- IF node checking `status === "completed"`
- Loop back to Wait if not complete
- Max retry cap: 15 attempts (~15 minutes) before routing to error branch

HeyGen also supports webhooks (via `X-Api-Key` authenticated endpoints at `https://api.heygen.com/v1/webhook/`), but the polling approach is simpler to implement and debug for a solo pipeline. Webhooks become worth the complexity at higher volume or if you want sub-60-second latency on completions.

---

### Error Handling

**Use: "Retry on Fail" setting on all HTTP Request nodes + a dedicated Error Trigger workflow.**

Configure every HTTP Request node (Sandcastle, ElevenLabs, HeyGen status check, cloud upload) with:
- Retry on Fail: ON
- Max Tries: 3
- Wait between retries: 5 seconds

Add a secondary error output wire from the HeyGen submission node to a notification path (e.g., a simple Slack or email node) so you know when a video fails after all retries. The pipeline should log the failure and continue to the next video rather than halting the entire run.

---

## API Integrations

### ElevenLabs — Text to Speech

**Authentication:** API key in `xi-api-key` header. Store in n8n Credentials as "Header Auth."

**Endpoint:**
```
POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
```

**Request body (JSON):**
```json
{
  "text": "{{script_text}}",
  "model_id": "eleven_turbo_v2_5",
  "voice_settings": {
    "stability": 0.5,
    "similarity_boost": 0.75
  }
}
```

**Response:** Raw binary audio (MP3 by default at `audio/mpeg`). In the HTTP Request node, set "Response Format" to "File" to receive this as binary data attached to the item. The binary property will be named `data` by default — rename it to `audio` via a Set node immediately after to avoid confusion downstream.

**Voice ID:** Retrieve from `GET https://api.elevenlabs.io/v1/voices` using your API key. Select one voice ID for the personal brand and store it as a static value in the workflow. Do not call the voices endpoint on every run — it is unnecessary overhead.

**Model choice:** `eleven_turbo_v2_5` is the recommended model for batch content pipelines. It is faster and cheaper than `eleven_multilingual_v2` and quality is sufficient for lifestyle/motivation content. If you need multilingual output in the future, swap to `eleven_multilingual_v2`.

**Rate limits:** Pro plan allows 10 concurrent requests. Since the pipeline runs sequentially (batch size 1), concurrency is not a concern. Monitor the `character-count` response header to track monthly usage.

---

### HeyGen — AI Avatar Video Generation

**Authentication:** API key in `X-Api-Key` header. Store in n8n Credentials as "Header Auth."

**Step 1 — Submit video job:**
```
POST https://api.heygen.com/v2/video/generate
```

Request body requires `avatar_id`, `voice_id`, `script` (text), and aspect ratio. For vertical video (9:16):
```json
{
  "video_inputs": [
    {
      "character": {
        "type": "avatar",
        "avatar_id": "{{your_avatar_id}}",
        "avatar_style": "normal"
      },
      "voice": {
        "type": "text",
        "input_text": "{{script_text}}",
        "voice_id": "{{heygen_voice_id}}"
      }
    }
  ],
  "aspect_ratio": "9:16",
  "test": false
}
```

Response includes `video_id`. Extract it with `{{$json.data.video_id}}`.

**Step 2 — Poll for completion:**
```
GET https://api.heygen.com/v1/video_status.get?video_id={{video_id}}
```

Response field `data.status` cycles through `pending` → `processing` → `completed` (or `failed`). When `completed`, `data.video_url` contains the CDN URL to the final video file.

**Step 3 — Download the video:**
Use HTTP Request node with GET method pointed at `data.video_url`. Set "Response Format" to "File" to receive MP4 binary. Name the binary property `video` via Set node.

**Pre-run setup:** Call `GET https://api.heygen.com/v2/avatars` and `GET https://api.heygen.com/v2/voices` once manually (or via a setup workflow) to retrieve your `avatar_id` and `voice_id` values. Hardcode these in the workflow — they do not change run-to-run.

**Note on ElevenLabs + HeyGen together:** If you generate audio with ElevenLabs and want HeyGen to use that specific audio (rather than HeyGen's internal TTS), you need to upload the audio file to HeyGen first via their asset upload endpoint, then reference the asset ID in the video job. This is an advanced pattern. For simplicity in the initial build, use HeyGen's built-in voice synthesis (pass script text directly) or ElevenLabs exclusively and skip HeyGen's voice — do not attempt to pipe ElevenLabs binary audio into HeyGen's video generation in Phase 1.

---

### Sandcastle — Script Generation

**Confidence: LOW. No confirmed public REST API documented as of March 2026.**

The project specifies "Sandcastle" for script generation. Research identified two candidates:

- **sandcastles.ai** — An AI-powered short-form script writing tool with a web UI. As of early 2026, no public API documentation was found. The platform operates on a credit/subscription model designed for human users, not programmatic batch access.
- **withsandcastle.com** — A browser agent automation API (unrelated to script generation for content creators).

**Implication for the pipeline:** Before the pipeline can be built, you must verify whether sandcastles.ai exposes a REST API. Contact `support@sandcastles.ai` directly to confirm. Ask specifically:
- Does a REST API exist for script generation?
- What is the endpoint, authentication method, and request/response format?
- Are there rate limits for batch generation (3–5 scripts per call)?

**If no API exists, the fallback** is to replace Sandcastle with a direct call to an LLM API (OpenAI, Anthropic, or similar) using a detailed system prompt that replicates the script structure Sandcastle would produce. This is a one-node substitution in n8n and carries no architectural risk — the rest of the pipeline is unaffected.

**Do not design the pipeline around Sandcastle until API access is confirmed.** Build the pipeline with a placeholder Code node that returns mock scripts, then swap it for the real Sandcastle HTTP Request call once credentials and endpoints are verified.

---

## File Handling

### How n8n Handles Binary Files

n8n separates JSON data (visible in the Data tab) from binary files (visible in the Binary tab). Most nodes only see JSON. Binary data must be explicitly handled at each step.

Binary data in memory works fine for files under ~50MB. MP3 audio files (30–60 seconds) are typically 1–3MB. MP4 video files for 30–60 second vertical clips are typically 10–50MB. Both are within safe limits for memory-based binary handling.

For self-hosted n8n: increase the memory limit via `NODE_OPTIONS=--max-old-space-size=4096` in your environment if you process several large video files per run.

For n8n Cloud: binary data is handled automatically; no configuration needed, but large files (>50MB) may require filesystem binary mode — check your instance settings.

### The Binary Chain Pattern

Every step that produces or consumes a file must be wired correctly:

**ElevenLabs audio:**
```
HTTP Request (ElevenLabs POST)
  → Response Format: "File"
  → Binary property: "data"
Set node
  → Rename binary property "data" → "audio"
[Continue to cloud upload or HeyGen]
```

**HeyGen video download:**
```
HTTP Request (GET video_url from HeyGen CDN)
  → Response Format: "File"
  → Binary property: "data"
Set node
  → Rename binary property "data" → "video"
[Continue to cloud upload]
```

**Critical rule:** Always rename binary properties immediately after the HTTP Request node that creates them. Default property name `data` collides when you have both audio and video binary data on the same item.

**Passing binary between branches:** If you split the workflow into parallel branches at any point, binary data is scoped to the branch. Use a Merge node to reunite items before the upload step. For this pipeline's sequential architecture (one video at a time), this is not a concern.

---

## Cloud Storage

### Recommended: Google Drive

Google Drive has a first-party native n8n node with full Upload File support. It is the lowest-friction option and does not require self-hosted infrastructure.

**Node:** Google Drive node, Operation: "Upload File"

**Setup:**
1. Create a Google Cloud project and enable the Drive API.
2. Create OAuth2 credentials (or a Service Account for fully unattended operation — Service Account is recommended for a headless daily pipeline because OAuth2 tokens expire and require re-authorization).
3. Store credentials in n8n Credentials Manager as "Google Drive OAuth2 API" or "Google Service Account."

**Upload pattern:**
```
Google Drive node
  → Resource: "File"
  → Operation: "Upload"
  → Input Data Field Name: "video" (matches the renamed binary property)
  → File Name: "{{$now.format('YYYY-MM-DD')}}_video_{{$itemIndex}}.mp4"
  → Parent Folder: [folder ID from Drive URL]
```

Use a dated + indexed filename to avoid collisions between the 3–5 daily videos.

**Folder structure recommendation:**
```
/Content Pipeline/
  /2026-03-12/
    video_0.mp4
    video_1.mp4
    ...
```

Create the date subfolder dynamically using the Google Drive node's "Create Folder" operation at the start of each run, then pass the returned folder ID to all upload nodes.

### Alternative: AWS S3

Use S3 if you already have AWS infrastructure or need programmatic access to files by downstream services. n8n has a native S3 node. The pattern is identical: pass the binary property name as the "Binary Property" field on the S3 node.

S3 is preferable over Google Drive if you plan to add social media auto-posting later, as most posting tools (Buffer, Ayrshare, Postiz) can fetch from S3 URLs directly without re-downloading.

### Do Not Use: Local Filesystem

The n8n "Read/Write Files from Disk" node only works on self-hosted instances. Cloud-hosted n8n cannot write to a local disk. Even on self-hosted, do not use local filesystem as the terminal storage — it is not accessible to other services and is a data loss risk.

---

## Schedule & Trigger

### Recommended Configuration

**Node:** Schedule Trigger (n8n built-in core node)

**Settings:**
- Trigger Interval: Days
- Days Between Triggers: 1
- Trigger at Hour: 8 (or your preferred morning time)
- Trigger at Minute: 0

This fires the workflow once per day at 08:00 in the configured timezone.

**Alternative using custom Cron:**
```
0 8 * * *
```
Paste this into the "Custom Interval" field. Validates correctly with crontab.guru before use.

**Timezone:** Set explicitly at the workflow level (Settings > Timezone) or via the `GENERIC_TIMEZONE` environment variable on self-hosted instances. Do not leave it at the default if you care about exact timing — UTC offset drift is a common source of trigger misfires.

**Activation requirement:** The workflow must be toggled to Active (Published) in the n8n UI. A workflow in Draft/Inactive state will not fire on schedule.

**Operational gap:** n8n does not re-run missed schedules if the instance was down. For a daily content pipeline this is acceptable — a missed day is a missed day, not a cascading failure. If uptime is critical, run n8n on a managed cloud with SLA guarantees, or add an external monitoring cron (e.g., Cronitor, Betterstack) that pings n8n's health endpoint.

---

## Confidence Levels

| Area | Confidence | Basis |
|------|------------|-------|
| n8n Schedule Trigger setup | HIGH | Official n8n docs verified |
| n8n HTTP Request node for APIs | HIGH | Official n8n docs, multiple community templates |
| n8n Loop Over Items / SplitInBatches | HIGH | Official n8n docs |
| n8n Wait node polling pattern | HIGH | Official docs + community templates verified |
| n8n binary file handling pattern | HIGH | Official docs + community discussion |
| ElevenLabs API endpoint and auth | HIGH | Official ElevenLabs documentation confirmed |
| ElevenLabs native n8n node exists | HIGH | Official announcement May 2025 |
| HeyGen API endpoint and auth | HIGH | Official HeyGen documentation confirmed |
| HeyGen is async (polling required) | HIGH | Official docs + n8n workflow templates |
| HeyGen no native n8n node | HIGH | No node found; HTTP Request confirmed as correct approach |
| Google Drive native n8n node | HIGH | Official n8n integration docs |
| Sandcastle API availability | LOW | No public API documentation found; requires direct verification |
| ElevenLabs audio piped into HeyGen | LOW | Pattern is architecturally complex; not confirmed working in n8n without asset upload step |

---

## Sources

- [n8n HTTP Request node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- [n8n Schedule Trigger node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [n8n Wait node docs](https://docs.n8n.io/flow-logic/waiting/)
- [n8n Binary data docs](https://docs.n8n.io/data/binary-data/)
- [n8n Loop Over Items docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches/)
- [n8n Google Drive node docs](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googledrive/)
- [n8n Error handling docs](https://docs.n8n.io/flow-logic/error-handling/)
- [ElevenLabs n8n integration page](https://n8n.io/integrations/elevenlabs/)
- [ElevenLabs TTS API reference](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)
- [ElevenLabs official n8n node announcement](https://elevenlabs.io/agents/integrations/n8n)
- [HeyGen n8n integration page](https://n8n.io/integrations/heygen/)
- [HeyGen API quick start docs](https://docs.heygen.com/docs/quick-start)
- [HeyGen authentication docs](https://docs.heygen.com/reference/authentication)
- [HeyGen create video reference](https://docs.heygen.com/docs/create-video)
- [n8n HeyGen workflow template — AI avatar videos to YouTube](https://n8n.io/workflows/8622-generate-ai-avatar-videos-from-text-with-heygen-and-upload-to-youtube/)
- [n8n Async Video Polling Engine template](https://n8n.io/workflows/12684-async-video-polling-engine-background-job-handler-for-ai-video-generation/)
- [Sandcastles.ai platform](https://www.sandcastles.ai)
- [Video voiceover automation with n8n and Creatomate](https://creatomate.com/blog/how-to-create-videos-with-ai-voice-overs-using-n8n)
