# <img src="https://images.mindcloud.co/apps/icons/segmind-icon-square_1776091214415.png" alt="Segmind logo" width="28" height="28"> Segmind: Universal API

Segmind provides AI model, workflow, storage, endpoint, and fine-tuning APIs for media generation workloads.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/segmind/latest
- **Actions:** 130
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.segmind.com
- **Vendor API docs:** https://docs.segmind.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download Fine-Tuned Model File](actions/download-fine-tuned-model-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/segmind/actions/download-fine-tuned-model-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (130)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Asset](actions/upload-asset.md) | create |  |

### Bytedance Humo Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Bytedance Humo](actions/run-bytedance-humo.md) | create |  |

### Chatterbox Tts Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Chatterbox TTS](actions/run-chatterbox-tts.md) | create |  |

### Chatterbox Turbo Tts Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Chatterbox Turbo TTS](actions/run-chatterbox-turbo-tts.md) | create |  |

### Claude 4 Sonnet Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Claude 4 Sonnet](actions/run-claude-4-sonnet.md) | create |  |

### Claude 4.5 Sonnet Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Claude 4.5 Sonnet](actions/run-claude-4-5-sonnet.md) | create |  |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Credits](actions/get-user-credits.md) | read |  |

### Dataset Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fast Flux Dataset Upload URL](actions/get-fast-flux-dataset-upload-url.md) | read |  |
| [Get Flux Dataset Upload URL](actions/get-flux-dataset-upload-url.md) | read |  |
| [Get Flux Kontext Dataset Upload URL](actions/get-flux-kontext-dataset-upload-url.md) | read |  |
| [Get Flux Pro Dataset Upload URL](actions/get-flux-pro-dataset-upload-url.md) | read |  |
| [Get Qwen Dataset Upload URL](actions/get-qwen-dataset-upload-url.md) | read |  |

### Dedicated Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Add Dedicated Endpoint](actions/add-dedicated-endpoint.md) | create |  |
| [Delete Dedicated Endpoint](actions/delete-dedicated-endpoint.md) | delete |  |
| [List Dedicated Endpoints](actions/list-dedicated-endpoints.md) | read |  |
| [Update Dedicated Endpoint](actions/update-dedicated-endpoint.md) | update |  |

### Deepseek Chat Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Deepseek Chat](actions/run-deepseek-chat.md) | create |  |

### Deepseek Reasoner Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Deepseek Reasoner](actions/run-deepseek-reasoner.md) | create |  |

### Fine-tune Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fast Flux Fine-Tune Request](actions/create-fast-flux-fine-tune-request.md) | create |  |
| [Create Flux Fine-Tune Request](actions/create-flux-fine-tune-request.md) | create |  |
| [Create Flux Kontext Fine-Tune Request](actions/create-flux-kontext-fine-tune-request.md) | create |  |
| [Create Flux Pro Fine-Tune Request](actions/create-flux-pro-fine-tune-request.md) | create |  |
| [Create Qwen Fine-Tune Request](actions/create-qwen-fine-tune-request.md) | create |  |
| [Get Fine-Tune Request Details](actions/get-fine-tune-request-details.md) | read |  |
| [List Fine-Tune Requests](actions/list-fine-tune-requests.md) | read |  |

### Fine-tuned Model

| Action | Operation | Description |
| --- | --- | --- |
| [Make Fine-Tuned Model Private](actions/make-fine-tuned-model-private.md) | update |  |
| [Make Fine-Tuned Model Public](actions/make-fine-tuned-model-public.md) | update |  |

### Fine-tuned Model File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Fine-Tuned Model File](actions/download-fine-tuned-model-file.md) | read |  |

### Flux Canny Dev Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Canny Dev](actions/run-flux-canny-dev.md) | create |  |

### Flux Canny Pro Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Canny Pro](actions/run-flux-canny-pro.md) | create |  |

### Flux Controlnet Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Controlnet](actions/run-flux-controlnet.md) | create |  |

### Flux Depth Dev Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Depth Dev](actions/run-flux-depth-dev.md) | create |  |

### Flux Depth Pro Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Depth Pro](actions/run-flux-depth-pro.md) | create |  |

### Flux Fill Dev Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Fill Dev](actions/run-flux-fill-dev.md) | create |  |

### Flux Fill Pro Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Fill Pro](actions/run-flux-fill-pro.md) | create |  |

### Flux Image To Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Image to Image](actions/run-flux-img2img.md) | create |  |

### Flux Inpaint Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Inpaint](actions/run-flux-inpaint.md) | create |  |

### Flux Ipadapter Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux IPAdapter](actions/run-flux-ipadapter.md) | create |  |

### Flux Kontext Dev Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Kontext Dev](actions/run-flux-kontext-dev.md) | create |  |

### Flux Pulid Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux PuLID](actions/run-flux-pulid.md) | create |  |

### Flux Redux Dev Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Redux Dev](actions/run-flux-redux-dev.md) | create |  |

### Flux Redux Schnell Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Redux Schnell](actions/run-flux-redux-schnell.md) | create |  |

### Flux Schnell Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Flux Schnell](actions/run-flux-schnell.md) | create |  |

### Gemini 2 Flash Image Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Gemini 2 Flash Image Generation](actions/run-gemini-2-flash-image-generation.md) | create |  |

### Gemini 2.5 Flash Tts Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Gemini 2.5 Flash TTS](actions/run-gemini-2-5-flash-tts.md) | create |  |

### Gemini 2.5 Pro Tts Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Gemini 2.5 Pro TTS](actions/run-gemini-2-5-pro-tts.md) | create |  |

### Gpt 5 Mini Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT 5 Mini](actions/run-gpt-5-mini.md) | create |  |

### Gpt 5 Nano Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT 5 Nano](actions/run-gpt-5-nano.md) | create |  |

### Gpt 5 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT 5](actions/run-gpt-5.md) | create |  |

### Gpt Image 1 Edit Mini Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT Image 1 Edit Mini](actions/run-gpt-image-1-edit-mini.md) | create |  |

### Gpt Image 1 Mini Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT Image 1 Mini](actions/run-gpt-image-1-mini.md) | create |  |

### Gpt Image 1.5 Edit Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT Image 1.5 Edit](actions/run-gpt-image-1-5-edit.md) | create |  |

### Gpt Image 1.5 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run GPT Image 1.5](actions/run-gpt-image-1-5.md) | create |  |

### Grok 2 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Grok 2](actions/run-grok-2.md) | create |  |

### Grok 2 Vision Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Grok 2 Vision](actions/run-grok-2-vision.md) | create |  |

### Hailuo 02 Fast Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Hailuo 02 Fast](actions/run-hailuo-02-fast.md) | create |  |

### Hailuo 2.3 Fast Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Hailuo 2.3 Fast](actions/run-hailuo-2-3-fast.md) | create |  |

### Hailuo 2.3 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Hailuo 2.3](actions/run-hailuo-2-3.md) | create |  |

### Hidream L1 Fast Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Hidream L1 Fast](actions/run-hidream-l1-fast.md) | create |  |

### Ideogram 3 Reframe Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram 3 Reframe](actions/run-ideogram-3-reframe.md) | create |  |

### Ideogram 3 Remix Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram 3 Remix](actions/run-ideogram-3-remix.md) | create |  |

### Ideogram 3 Replace Background Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram 3 Replace Background](actions/run-ideogram-3-replace-background.md) | create |  |

### Ideogram Character Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram Character](actions/run-ideogram-character.md) | create |  |

### Ideogram Describe Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram Describe](actions/run-ideogram-describe.md) | create |  |

### Ideogram Image To Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram Image to Image](actions/run-ideogram-img-2-img.md) | create |  |

### Ideogram Text To Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Ideogram Text to Image](actions/run-ideogram-txt-2-img.md) | create |  |

### Image 01 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Image 01](actions/run-image-01.md) | create |  |

### Imagen 4 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Imagen 4](actions/run-imagen-4.md) | create |  |

### Kimi K2 Instruct 0905 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kimi K2 Instruct 0905](actions/run-kimi-k2-instruct-0905.md) | create |  |

### Kling 2.6 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kling 2.6](actions/run-kling-2-6.md) | create |  |

### Kling 2.6 Standard Motion Control Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kling 2.6 Standard Motion Control](actions/run-kling-2-6-standard-motion-control.md) | create |  |

### Kling 3 Pro Image To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kling 3 Pro Image to Video](actions/run-kling-3-pro-image2video.md) | create |  |

### Kling 3 Pro Text To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kling 3 Pro Text to Video](actions/run-kling-3-pro-text2video.md) | create |  |

### Kling 3 Text To Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Kling 3 Text to Image](actions/run-kling-3-text2image.md) | create |  |

### Ltx 2 Fast Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run LTX 2 Fast](actions/run-ltx-2-fast.md) | create |  |

### Ltx 2 Pro Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run LTX 2 Pro](actions/run-ltx-2-pro.md) | create |  |

### Ltx Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run LTX Video](actions/run-ltx-video.md) | create |  |

### Luma Ray Image To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Luma Ray Image to Video](actions/run-luma-ray-img-2-video.md) | create |  |

### Luma Ray Text To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Luma Ray Text to Video](actions/run-luma-ray-txt-2-video.md) | create |  |

### Minimax Ai Live Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Minimax AI Live](actions/run-minimax-ai-live.md) | create |  |

### Minimax Ai Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Minimax AI](actions/run-minimax-ai.md) | create |  |

### Mochi 1 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Mochi 1](actions/run-mochi-1.md) | create |  |

### Model Inference

| Action | Operation | Description |
| --- | --- | --- |
| [Run Fast Flux Schnell](actions/run-fast-flux-schnell.md) | create |  |
| [Run Flux 1.1 Pro Ultra](actions/run-flux-1-1-pro-ultra.md) | create |  |
| [Run Flux 2 Flex](actions/run-flux-2-flex.md) | create |  |
| [Run Flux 2 Klein 4B](actions/run-flux-2-klein-4b.md) | create |  |
| [Run Flux 2 Klein 9B](actions/run-flux-2-klein-9b.md) | create |  |
| [Run Flux 2 Max](actions/run-flux-2-max.md) | create |  |
| [Run Flux 2 Pro](actions/run-flux-2-pro.md) | create |  |
| [Run Flux Dev](actions/run-flux-dev.md) | create |  |
| [Run Flux Kontext Max](actions/run-flux-kontext-max.md) | create |  |
| [Run Flux Kontext Pro](actions/run-flux-kontext-pro.md) | create |  |
| [Run Flux Pro](actions/run-flux-pro.md) | create |  |
| [Run GPT Image 1](actions/run-gpt-image-1.md) | create |  |
| [Run GPT Image 1 Edit](actions/run-gpt-image-1-edit.md) | create |  |
| [Run Hunyuan Video](actions/run-hunyuan-video.md) | create |  |
| [Run Ideogram 3](actions/run-ideogram-3.md) | create |  |
| [Run Kling 2.1](actions/run-kling-2-1.md) | create |  |
| [Run Kling 2.5 Turbo](actions/run-kling-2-5-turbo.md) | create |  |
| [Run Kling 2.6 Pro Motion Control](actions/run-kling-2-6-pro-motion-control.md) | create |  |
| [Run Minimax AI Director](actions/run-minimax-ai-director.md) | create |  |
| [Run Nano Banana](actions/run-nano-banana.md) | create |  |
| [Run Nano Banana 2](actions/run-nano-banana-2.md) | create |  |
| [Run Nano Banana Pro](actions/run-nano-banana-pro.md) | create |  |
| [Run Qwen Image](actions/run-qwen-image.md) | create |  |
| [Run Seedance Pro](actions/run-seedance-pro.md) | create |  |
| [Run Seedream 4](actions/run-seedream-4.md) | create |  |
| [Run Veo 3](actions/run-veo-3.md) | create |  |
| [Run Wan 2.2 I2V Fast](actions/run-wan-2-2-i2v-fast.md) | create |  |

### Multi Image Kontext Max Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Multi Image Kontext Max](actions/run-multi-image-kontext-max.md) | create |  |

### Multi Image Kontext Pro Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Multi Image Kontext Pro](actions/run-multi-image-kontext-pro.md) | create |  |

### Myshell Tts Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run MyShell TTS](actions/run-myshell-tts.md) | create |  |

### P Image Edit Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run P Image Edit](actions/run-p-image-edit.md) | create |  |

### P Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run P Image](actions/run-p-image.md) | create |  |

### Pixverse 4.5 Effects Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 4.5 Effects](actions/run-pixverse-4-5-effects.md) | create |  |

### Pixverse 4.5 Transition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 4.5 Transition](actions/run-pixverse-4-5-transition.md) | create |  |

### Pixverse 4.5 Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 4.5 Video](actions/run-pixverse-4-5-video.md) | create |  |

### Pixverse 5 Extend Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 5 Extend](actions/run-pixverse-5-extend.md) | create |  |

### Pixverse 5 Transition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 5 Transition](actions/run-pixverse-5-transition.md) | create |  |

### Pixverse 5 Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse 5 Video](actions/run-pixverse-5-video.md) | create |  |

### Pixverse Image To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse Image to Video](actions/run-pixverse-image2video.md) | create |  |

### Pixverse Text To Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse Text to Video](actions/run-pixverse-text2video.md) | create |  |

### Pixverse Transition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse Transition](actions/run-pixverse-transition.md) | create |  |

### Pixverse V6 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Pixverse V6](actions/run-pixverse-v6.md) | create |  |

### Qwen Image Edit Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Qwen Image Edit](actions/run-qwen-image-edit.md) | create |  |

### Recraft V3 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Recraft V3](actions/run-recraft-v3.md) | create |  |

### Runway Gen4 Turbo Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Runway Gen4 Turbo](actions/run-runway-gen4-turbo.md) | create |  |

### Sora 2 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Sora 2](actions/run-sora-2.md) | create |  |

### Veo 2 Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Veo 2](actions/run-veo-2.md) | create |  |

### Wan 2.2 T2v Fast Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Wan 2.2 T2V Fast](actions/run-wan-2-2-t2v-fast.md) | create |  |

