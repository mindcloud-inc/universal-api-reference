# <img src="https://images.mindcloud.co/apps/icons/apiframe_1775080150780.png" alt="Apiframe logo" width="28" height="28"> Apiframe: Universal API

Unified AI generation API for image, video, audio, and media-upload workflows across Midjourney, Ideogram, Flux, Luma, Suno, Udio, and related Apiframe endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apiframe/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.apiframe.pro
- **Vendor API docs:** https://docs.apiframe.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apiframe/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Audio](actions/upload-audio.md) | create | Uploads audio to Apiframe and returns a song task ID and URL. |
| [Upload Image](actions/upload-image.md) | create | Uploads an image to Apiframe and returns its URL. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves your Apiframe account details and credits. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Blend Images](actions/blend-images.md) | create | Creates an image blending task in Apiframe. |
| [Create Image Variations](actions/create-image-variations.md) | create | Creates image variations from a previous Apiframe task. |
| [Describe Ideogram Image](actions/describe-ideogram-image.md) | create | Creates an Ideogram image description task in Apiframe. |
| [Extend Luma Video](actions/extend-luma-video.md) | create | Creates a Luma video extension task in Apiframe. |
| [Extend Suno Song](actions/extend-suno-song.md) | create | Creates a Suno song extension task in Apiframe. |
| [Extend Video](actions/extend-video.md) | create | Creates a video extension task in Apiframe. |
| [Generate AI Photos](actions/generate-ai-photos.md) | create | Creates an AI photo generation task in Apiframe. |
| [Generate Flux Image](actions/generate-flux-image.md) | create | Creates a Flux image generation task in Apiframe. |
| [Generate Ideogram Image](actions/generate-ideogram-image.md) | create | Creates an Ideogram image generation task in Apiframe. |
| [Generate Image](actions/generate-image.md) | create | Creates an image generation task in Apiframe. |
| [Generate Image Prompts](actions/generate-image-prompts.md) | create | Creates four image prompts from an image in Apiframe. |
| [Generate Luma Video](actions/generate-luma-video.md) | create | Creates a Luma video generation task in Apiframe. |
| [Generate Suno Song](actions/generate-suno-song.md) | create | Creates a Suno song generation task in Apiframe. |
| [Generate Udio Song](actions/generate-udio-song.md) | create | Creates a Udio song generation task in Apiframe. |
| [Generate Video](actions/generate-video.md) | create | Creates a video generation task in Apiframe. |
| [Get Image Seed](actions/get-image-seed.md) | read | Retrieves an Apiframe image seed by task ID. |
| [Get Task Result](actions/get-task-result.md) | read | Retrieves an Apiframe task result by task ID. |
| [Get Task Results](actions/get-task-results.md) | read | Retrieves multiple Apiframe task results by task IDs. |
| [Outpaint Image](actions/outpaint-image.md) | create | Creates an image outpainting task in Apiframe. |
| [Pan Image](actions/pan-image.md) | create | Creates an image panning task in Apiframe. |
| [Redraw Image Region](actions/redraw-image-region.md) | create | Creates an image region redraw task in Apiframe. |
| [Remix Ideogram Image](actions/remix-ideogram-image.md) | create | Creates an Ideogram remix task in Apiframe. |
| [Reroll Images](actions/reroll-images.md) | create | Creates rerolled images from a previous Apiframe task. |
| [Swap Face](actions/swap-face.md) | create | Creates a face swap task in Apiframe. |
| [Train AI Photo Model](actions/train-ai-photo-model.md) | create | Creates an AI photo training task in Apiframe. |
| [Upload and Prepare Training Images](actions/upload-and-prepare-training-images.md) | create | Uploads and prepares AI photo training images in Apiframe. |
| [Upscale Ideogram Image](actions/upscale-ideogram-image.md) | create | Creates an Ideogram image upscale task in Apiframe. |

