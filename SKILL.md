---
name: nocto-skill
description: Call Nocto API capabilities (content moderation, image/video watermark removal, video upscaling, subtitle rendering, speech recognition, subtitle extraction and translation), check balance, or connect to the Nocto remote MCP endpoint.
---

# Nocto API Skill

Use this skill when the user wants to call a Nocto capability, inspect the remaining balance, list public capabilities, or connect an agent to the remote MCP endpoint.

## Endpoints

- Gateway (all capability calls, balance, MCP): `https://run.noctoapi.com`
- Public catalog and docs: `https://noctoapi.com/api/capabilities` and `https://noctoapi.com/docs`

## Credentials

- `NOCTO_API_KEY`: Nocto API key. Send it as `Authorization: Bearer $NOCTO_API_KEY`.
- `NOCTO_BASE_URL`: optional override of the gateway origin. Defaults to `https://run.noctoapi.com`.

Never print the full API key in logs or chat.

## Discover capabilities

Use the public catalog. It needs no API key and returns, for each capability, its `public_id`, `endpoint_path`, `http_method`, `is_async`, pricing, and `doc_schema` (parameters, notes, example request and response):

```bash
curl --location 'https://noctoapi.com/api/capabilities'
```

Do not use `GET /v1/models` for discovery; the catalog above is the source of truth.

Use the capability **public ID** as `model`. Do not invent upstream provider names.

| public_id | Endpoint | Mode | Request format |
| --- | --- | --- | --- |
| `moderation-multimodal` | `POST /v1/moderations` | sync | JSON |
| `image-watermark-remove` | `POST /v1/images/edits` | sync | JSON (`image_url`) or multipart (`image=@file`) |
| `audio-subtitles-translate` | `POST /v1/chat/completions` | sync | JSON |
| `audio-asr` | `POST /v1/audio/transcriptions` | sync | multipart/form-data (`file=@...`) |
| `audio-subtitles-auto` | `POST /v1/audio/transcriptions` | sync | multipart/form-data (`file=@...`) |
| `video-watermark-remove` | `POST /v1/videos` | async | JSON |
| `video-watermark-remove-audit` | `POST /v1/videos` | async | JSON |
| `video-watermark-remove-vsr` | `POST /v1/videos` | async | JSON |
| `video-upscale` | `POST /v1/videos` | async | JSON |
| `video-subtitle-render` | `POST /v1/videos` | async | JSON |

Always send `Authorization: Bearer $NOCTO_API_KEY`. Check the balance before expensive calls.

## 1. Sync JSON capabilities

### moderation-multimodal

```bash
curl --location 'https://run.noctoapi.com/v1/moderations' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "moderation-multimodal",
    "input": [
      {"type": "text", "text": "Check this post"},
      {"type": "image_url", "image_url": {"url": "https://cdn.example.com/sample.jpg"}}
    ]
  }'
```

`input` can be a plain string or an array of `text` / `image_url` items. Decide pass/fail from `results[0].flagged`.

### image-watermark-remove

```bash
curl --location 'https://run.noctoapi.com/v1/images/edits' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"model": "image-watermark-remove", "image_url": "https://cdn.example.com/watermarked.png"}'
```

Or upload a local file:

```bash
curl --location 'https://run.noctoapi.com/v1/images/edits' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --form 'model=image-watermark-remove' \
  --form 'image=@input.png'
```

The cleaned image is returned as Base64 PNG in `data[0].b64_json` (there is no `url` field). Processing usually takes 30-60 seconds, so use a client timeout of at least 90 seconds.

### audio-subtitles-translate

`messages[0].content` is a JSON **string** containing `target_languages` (array) and `cues`:

```bash
curl --location 'https://run.noctoapi.com/v1/chat/completions' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "audio-subtitles-translate",
    "stream": false,
    "messages": [
      {"role": "user", "content": "{\"target_languages\": [\"en\"], \"cues\": [{\"start_ms\": 1000, \"end_ms\": 4000, \"text\": \"你好，欢迎使用灵枭平台。\"}]}"}
    ]
  }'
```

The translation is a JSON string in `choices[0].message.content`; parse it again. Its shape is `{"counts": {...}, "model_version": "...", "results": {"en": [{"cue_id": "...", "start_ms": ..., "end_ms": ..., "status": "succeeded", "text": "..."}]}}` (no top-level `cues`). With `"stream": true` the response is SSE: ignore `: ping` heartbeat comments and concatenate `choices[0].delta.content` until `data: [DONE]`. Use a client timeout of at least 90 seconds, or `stream: true`.

## 2. Multipart audio capabilities

`audio-asr` and `audio-subtitles-auto` only accept `multipart/form-data`. Sending JSON fails.

```bash
curl --location 'https://run.noctoapi.com/v1/audio/transcriptions' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --form 'model=audio-asr' \
  --form 'file=@sample.mp3' \
  --form 'response_format=verbose_json'

curl --location 'https://run.noctoapi.com/v1/audio/transcriptions' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --form 'model=audio-subtitles-auto' \
  --form 'file=@clip.mp4' \
  --form 'response_format=verbose_json'
```

`response_format` can be `json`, `verbose_json`, `srt`, `vtt`, or `text`. For `audio-subtitles-auto`, the input must contain recognizable speech or burned-in subtitles. Processing usually takes 20-30 seconds.

## 3. Async video capabilities (3-step loop)

Step 1: submit the task. `prompt` is a JSON **string**.

```bash
curl --location 'https://run.noctoapi.com/v1/videos' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "video-watermark-remove",
    "resolution": "720p",
    "prompt": "{\"video_url\": \"https://cdn.example.com/source.mp4\"}"
  }'
```

The response contains the task `id` (`task_...`).

Step 2: poll every 5-10 seconds until `status` is `completed` (or `failed`, see `error`):

```bash
curl --location 'https://run.noctoapi.com/v1/videos/task_xxx' \
  --header "Authorization: Bearer $NOCTO_API_KEY"
```

When completed, `url` is the relative path `/v1/videos/task_xxx/content`. `seconds` is a string such as `"5"`.

Step 3: download the result (the Authorization header is required; without it the server returns 401):

```bash
curl --location 'https://run.noctoapi.com/v1/videos/task_xxx/content' \
  --header "Authorization: Bearer $NOCTO_API_KEY" \
  --output result.mp4
```

Result files are guaranteed to stay available for 72 hours from task completion; after that they may be deleted, so download and store them promptly.

Video tasks are pre-charged on submit and automatically refunded if the task fails.

## Balance

```bash
curl --location 'https://run.noctoapi.com/api/usage/token/' \
  --header "Authorization: Bearer $NOCTO_API_KEY"
```

`data.total_available` is the remaining quota; 500000 quota = $1.00.

## CLI

```bash
npm install -g github:NoCtoApi/nocto-cli
nocto capabilities
nocto balance
nocto run moderation-multimodal --data '{"input":"Check this post"}'
```

`nocto run` sends JSON only, so use `curl --form` for `audio-asr` and `audio-subtitles-auto`.

## Remote MCP

Endpoint: `https://run.noctoapi.com/mcp`

```json
{
  "mcpServers": {
    "nocto": {
      "url": "https://run.noctoapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

MCP tools:

- `nocto_list_capabilities`
- `nocto_get_balance`
- one tool per enabled capability public ID

Every capability tool call goes through the gateway relay and billing pipeline. MCP tool calls send JSON arguments, so for file-upload capabilities (`audio-asr`, `audio-subtitles-auto`) and for downloading async video results, use the HTTP endpoints above.

## Errors

- `401`: missing or invalid API key (also returned when downloading video content without the Authorization header)
- `403`: key, IP, or account is not allowed
- `404`: unknown capability public ID
- `429`: rate limited; retry with backoff
- insufficient quota: top up or redeem a code, then retry
- client timeout on long sync calls: raise the timeout to at least 90 seconds
