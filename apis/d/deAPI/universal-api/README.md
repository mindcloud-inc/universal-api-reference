# <img src="https://images.mindcloud.co/apps/icons/de-api_1776088101079.png" alt="deAPI logo" width="28" height="28"> deAPI: Universal API

Run image, video, audio, OCR, transcription, embeddings, and other open-source AI workloads through deAPI's unified inference API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deAPI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://deapi.ai/
- **Vendor API docs:** https://docs.deapi.ai/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Balance](actions/get-current-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deAPI/actions/get-current-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Audio Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text-to-Speech Job](actions/create-text-to-speech-job.md) | create | Creates a text-to-speech job in deAPI. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Balance](actions/get-current-balance.md) | read | Retrieves your current account balance from deAPI. |

### Embedding Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text-to-Embedding Job](actions/create-text-to-embedding-job.md) | create | Creates a text-to-embedding job in deAPI. |

### Image Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text-to-Image Job](actions/create-text-to-image-job.md) | create | Creates a text-to-image job in deAPI. |

### Image Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Enhance Image Prompt](actions/enhance-image-prompt.md) | read | Enhances a text-to-image prompt in deAPI. |

### Image Prompt Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Image Prompt Price](actions/calculate-image-prompt-price.md) | read | Calculates image prompt enhancement pricing in deAPI. |

### Job Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request Status](actions/get-request-status.md) | read | Retrieves the status of an inference job from deAPI. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves available inference models from deAPI. |

### Music Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text-to-Music Job](actions/create-text-to-music-job.md) | create | Creates a text-to-music job in deAPI. |

### Sample Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Prompts](actions/get-sample-prompts.md) | read | Retrieves sample prompts for AI tasks from deAPI. |

### Speech Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Enhance Speech Prompt](actions/enhance-speech-prompt.md) | read | Enhances a text-to-speech prompt in deAPI. |

### Text-to-embedding Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Text-to-Embedding Price](actions/calculate-text-to-embedding-price.md) | read | Calculates text-to-embedding request pricing in deAPI. |

### Text-to-image Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Text-to-Image Price](actions/calculate-text-to-image-price.md) | read | Calculates text-to-image request pricing in deAPI. |

### Text-to-music Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Text-to-Music Price](actions/calculate-text-to-music-price.md) | read | Calculates text-to-music request pricing in deAPI. |

### Text-to-speech Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Text-to-Speech Price](actions/calculate-text-to-speech-price.md) | read | Calculates text-to-speech request pricing in deAPI. |

### Text-to-video Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Text-to-Video Price](actions/calculate-text-to-video-price.md) | read | Calculates text-to-video request pricing in deAPI. |

### Transcription Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video Transcription Job](actions/create-transcription-job.md) | create |  |

### Transcription Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Video Transcription Price](actions/calculate-transcription-price.md) | read |  |

### Video Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text-to-Video Job](actions/create-text-to-video-job.md) | create | Creates a text-to-video job in deAPI. |

