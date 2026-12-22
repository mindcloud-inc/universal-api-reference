# <img src="https://images.mindcloud.co/apps/icons/stability-ai-icon-square_1775848806894.png" alt="Stable Diffusion logo" width="28" height="28"> Stable Diffusion: Universal API

Generate, edit, upscale, control, and retrieve AI media outputs across Stability AI image, audio, 3D, and async result APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stableDiffusion/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stability.ai
- **Vendor API docs:** https://platform.stability.ai/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stableDiffusion/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Stable Diffusion. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves account balance from Stable Diffusion. |

### Engine

| Action | Operation | Description |
| --- | --- | --- |
| [List Engines](actions/list-engines.md) | read | Retrieves available engines from Stable Diffusion. |

### Stableaudiogeneration

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Audio From Text](actions/generate-audio-from-text.md) | create | Generates audio from text in Stable Diffusion. |
| [Inpaint Audio](actions/inpaint-audio.md) | create | Inpaints audio in Stable Diffusion. |
| [Transform Audio From Audio](actions/transform-audio-from-audio.md) | create | Transforms audio from an input clip in Stable Diffusion. |

### Stablegenerationresult

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation Result](actions/get-generation-result.md) | read | Retrieves a generation result from Stable Diffusion. |

### Stableimagecontrol

| Action | Operation | Description |
| --- | --- | --- |
| [Control Sketch Image](actions/control-sketch-image.md) | create | Generates an image from a sketch in Stable Diffusion. |
| [Control Structure Image](actions/control-structure-image.md) | create | Generates an image from structure guidance in Stable Diffusion. |
| [Control Style Image](actions/control-style-image.md) | create | Generates an image from style guidance in Stable Diffusion. |
| [Transfer Style Image](actions/transfer-style-image.md) | create | Transfers image style in Stable Diffusion. |

### Stableimageedit

| Action | Operation | Description |
| --- | --- | --- |
| [Erase Image Region](actions/erase-image-region.md) | create | Erases a region from an image in Stable Diffusion. |
| [Inpaint Image](actions/inpaint-image.md) | create | Inpaints an image in Stable Diffusion. |
| [Inpaint Legacy Image](actions/inpaint-legacy-image.md) | create | Inpaints an image with the legacy Stable Diffusion endpoint. |
| [Mask XL Image](actions/mask-xl-image.md) | create | Masks an XL image in Stable Diffusion. |
| [Outpaint Image](actions/outpaint-image.md) | create | Outpaints an image in Stable Diffusion. |
| [Remove Background](actions/remove-background.md) | create | Removes an image background in Stable Diffusion. |
| [Replace Background And Relight](actions/replace-background-and-relight.md) | create | Replaces an image background and relights the subject in Stable Diffusion. |
| [Search And Recolor](actions/search-and-recolor.md) | create | Recolors matched content in an image in Stable Diffusion. |
| [Search And Replace](actions/search-and-replace.md) | create | Replaces matched content in an image in Stable Diffusion. |
| [Transform XL Image](actions/transform-xl-image.md) | create | Transforms an XL image in Stable Diffusion. |

### Stableimagegeneration

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Core Image](actions/generate-core-image.md) | create | Generates an image with Stable Diffusion Core. |
| [Generate SD3 Image](actions/generate-sd3-image.md) | create | Generates an image with Stable Diffusion SD3. |
| [Generate Ultra Image](actions/generate-ultra-image.md) | create | Generates an image with Stable Diffusion Ultra. |
| [Generate XL Image](actions/generate-xl-image.md) | create | Generates an XL image in Stable Diffusion. |

### Stableimageupscale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Upscale Result](actions/get-async-upscale-result.md) | read | Retrieves an asynchronous upscale result from Stable Diffusion. |
| [Get Creative Upscale Result](actions/get-creative-upscale-result.md) | read | Retrieves a creative upscale result from Stable Diffusion. |
| [Submit Async Upscale](actions/submit-async-upscale.md) | create | Submits an asynchronous upscale request to Stable Diffusion. |
| [Upscale Image Conservative](actions/upscale-image-conservative.md) | create | Upscales an image with Stable Diffusion Conservative. |
| [Upscale Image Creative](actions/upscale-image-creative.md) | create | Upscales an image creatively in Stable Diffusion. |
| [Upscale Image Fast](actions/upscale-image-fast.md) | create | Upscales an image with Stable Diffusion Fast. |

