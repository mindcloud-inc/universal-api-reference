# <img src="https://images.mindcloud.co/apps/icons/models-lab_1778005652684.png" alt="ModelsLab logo" width="28" height="28"> ModelsLab: Universal API

ModelsLab provides AI APIs for image generation, video generation, audio and voice workflows, 3D generation, image editing, and related account utilities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/modelsLab/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://modelslab.com
- **Vendor API docs:** https://docs.modelslab.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Processing Requests](actions/check-processing-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/check-processing-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### 3d Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Text To 3D](actions/generate-text-to3d.md) | create | Creates a 3D asset from text in ModelsLab. |

### Background Removal

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Image Background](actions/remove-image-background.md) | create | Creates a background-removed image in ModelsLab. |

### Face Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Face](actions/generate-face.md) | create | Creates a generated face image in ModelsLab. |

### Flux Image Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Flux Image](actions/generate-flux-image.md) | create | Creates a Flux image in ModelsLab. |

### Generated Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Generated Assets](actions/list-generated-assets.md) | read | Retrieves generated assets from ModelsLab. |

### Image Caption

| Action | Operation | Description |
| --- | --- | --- |
| [Caption Image](actions/caption-image.md) | create | Creates an image caption in ModelsLab. |

### Image Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Realtime Image](actions/generate-realtime-image.md) | create | Creates a realtime image in ModelsLab. |

### Image Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Image Result](actions/fetch-image-result.md) | read | Retrieves a generated image result from ModelsLab. |

### Image Inpaint

| Action | Operation | Description |
| --- | --- | --- |
| [Inpaint Image](actions/inpaint-image.md) | create | Creates an inpainted image in ModelsLab. |

### Image To 3d Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image To 3D](actions/generate-image-to3d.md) | create | Creates a 3D asset from an image in ModelsLab. |

### Image To Video Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image To Video](actions/generate-image-to-video.md) | create | Creates a video from an image in ModelsLab. |

### Image Transformation

| Action | Operation | Description |
| --- | --- | --- |
| [Transform Image](actions/transform-image.md) | create | Creates a transformed image in ModelsLab. |

### Image Upscale

| Action | Operation | Description |
| --- | --- | --- |
| [Upscale Image](actions/upscale-image.md) | create | Creates an upscaled image in ModelsLab. |

### Interior Design

| Action | Operation | Description |
| --- | --- | --- |
| [Design Interior](actions/design-interior.md) | create | Creates an interior design image in ModelsLab. |

### Object Removal

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Object From Image](actions/remove-object-from-image.md) | create | Creates an object-removed image in ModelsLab. |

### Processing Request Count

| Action | Operation | Description |
| --- | --- | --- |
| [Check Processing Requests](actions/check-processing-requests.md) | read | Retrieves processing request counts from ModelsLab. |

### Prompt Safety Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Prompt Safety](actions/check-prompt-safety.md) | read | Checks a prompt for safety issues in ModelsLab. |

### Public Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Models](actions/list-public-models.md) | read | Retrieves public models from ModelsLab. |

### Sound Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Sound Effect](actions/generate-sound-effect.md) | create | Creates a sound effect in ModelsLab. |

### Speech Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Text To Speech](actions/generate-text-to-speech.md) | create | Creates speech audio from text in ModelsLab. |

### Trained Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Trained Models](actions/list-trained-models.md) | read | Retrieves trained models from ModelsLab. |

### Video Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Text To Video](actions/generate-text-to-video.md) | create | Creates a video from text in ModelsLab. |

### Video Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Video Result](actions/fetch-video-result.md) | read | Retrieves a generated video result from ModelsLab. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Uploaded Voices](actions/list-uploaded-voices.md) | read | Retrieves uploaded voices from ModelsLab. |

### Voice Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Voice Result](actions/fetch-voice-result.md) | read | Retrieves a generated voice result from ModelsLab. |

