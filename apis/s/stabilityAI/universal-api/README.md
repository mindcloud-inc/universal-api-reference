# <img src="https://images.mindcloud.co/apps/icons/stability-ai-icon_1778187995942.png" alt="Stability AI logo" width="28" height="28"> Stability AI: Universal API

Generate and edit images, audio, and 3D assets with Stability AI's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stabilityAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stability.ai
- **Vendor API docs:** https://platform.stability.ai/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Async Generation Result](actions/fetch-async-generation-result.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-async-generation-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "generation-result-id"
  }
}'
```

## Actions (23)

### 3d Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Fast 3D Asset](actions/generate-fast3-d-asset.md) | create | Creates a 3D asset in Stability AI from one image. |
| [Generate Point Aware 3D Asset](actions/generate-point-aware3-d-asset.md) | create | Creates a point-aware 3D asset in Stability AI. |

### Async Relight Job

| Action | Operation | Description |
| --- | --- | --- |
| [Replace Background And Relight](actions/replace-background-and-relight.md) | update | Updates an image in Stability AI with background replacement. |

### Async Upscale Job

| Action | Operation | Description |
| --- | --- | --- |
| [Creative Upscale Image](actions/creative-upscale-image.md) | create | Upscales an image in Stability AI with creative mode. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Audio From Audio](actions/generate-audio-from-audio.md) | create | Creates audio in Stability AI from an audio sample. |
| [Generate Audio From Text](actions/generate-audio-from-text.md) | create | Creates audio in Stability AI from a text prompt. |
| [Inpaint Audio](actions/inpaint-audio.md) | update | Updates audio in Stability AI with inpainting. |

### Creative Upscale Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Creative Upscale Result](actions/fetch-creative-upscale-result.md) | read | Retrieves a creative upscale result from Stability AI. |

### Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Async Generation Result](actions/fetch-async-generation-result.md) | read | Retrieves an asynchronous generation result from Stability AI. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Conservative Upscale Image](actions/conservative-upscale-image.md) | create | Upscales an image in Stability AI with conservative mode. |
| [Control Sketch Image](actions/control-sketch-image.md) | create | Creates an image in Stability AI from a sketch. |
| [Control Structure Image](actions/control-structure-image.md) | create | Creates an image in Stability AI from image structure. |
| [Control Style Image](actions/control-style-image.md) | create | Creates an image in Stability AI from a style guide. |
| [Fast Upscale Image](actions/fast-upscale-image.md) | create | Upscales an image in Stability AI with fast mode. |
| [Generate Image Core](actions/generate-image-core.md) | create | Creates an image in Stability AI with Core. |
| [Generate Image SD3](actions/generate-image-sd3.md) | create | Creates an image in Stability AI with SD3. |
| [Generate Image Ultra](actions/generate-image-ultra.md) | create | Creates an image in Stability AI with Ultra. |
| [Inpaint Image](actions/inpaint-image.md) | update | Updates an image in Stability AI with inpainting. |
| [Outpaint Image](actions/outpaint-image.md) | update | Updates an image in Stability AI with outpainting. |
| [Remove Image Background](actions/remove-image-background.md) | create | Removes an image background in Stability AI. |
| [Search And Recolor Image](actions/search-and-recolor-image.md) | update | Updates an image in Stability AI by search and recolor. |
| [Search And Replace Image](actions/search-and-replace-image.md) | update | Updates an image in Stability AI by search and replace. |
| [Transfer Image Style](actions/transfer-image-style.md) | update | Updates an image in Stability AI with style transfer. |

