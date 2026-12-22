# <img src="https://images.mindcloud.co/apps/icons/deep-image_1774297503978.png" alt="DeepImage logo" width="28" height="28"> DeepImage: Universal API

DeepImage: Enhance, upscale, and transform images

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deepImage/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://deep-image.ai/
- **Vendor API docs:** https://documentation.deep-image.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepImage/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves your account information from DeepImage. |

### Image Processing Job

| Action | Operation | Description |
| --- | --- | --- |
| [Accurate Business Avatar](actions/accurate-business-avatar.md) | create | Creates an accurate business avatar in DeepImage. |
| [Auto Enhance Flux2 Klein 9B](actions/auto-enhance-flux2-klein9b.md) | create | Creates an image with Auto Enhance Klein 9B in DeepImage. |
| [Auto Enhance Generative](actions/auto-enhance-generative.md) | create | Creates a generatively enhanced image in DeepImage. |
| [Auto Enhance Pro](actions/auto-enhance-pro.md) | create | Creates an image with Auto Enhance Pro in DeepImage. |
| [Auto Enhance Qwen](actions/auto-enhance-qwen.md) | create | Creates an image with Auto Enhance Qwen in DeepImage. |
| [Business Avatar Generation](actions/business-avatar-generation.md) | create | Creates a business avatar image in DeepImage. |
| [Doodle to Image](actions/doodle-to-image.md) | create | Creates an image from a doodle in DeepImage. |
| [Face Swap](actions/face-swap.md) | create | Creates a face-swapped image in DeepImage. |
| [Generate Product Scene (Blended)](actions/generate-product-scene-blended.md) | create | Creates a blended product scene in DeepImage. |
| [Generate Product Scene (Fully Generative)](actions/generate-product-scene-fully-generative.md) | create | Creates a fully generative product scene in DeepImage. |
| [Generative Upscale](actions/generative-upscale.md) | create | Creates a generatively upscaled image in DeepImage. |
| [Inpainting / Outpainting](actions/inpainting-outpainting.md) | create | Creates an inpainted or outpainted image in DeepImage. |
| [Prompt-Based Image Editing](actions/prompt-based-image-editing.md) | create | Creates an edited image from a prompt in DeepImage. |
| [Storage-to-Storage Processing](actions/storage-to-storage-processing.md) | create | Queues storage-to-storage image processing in DeepImage. |
| [Text-to-Image Generation](actions/text-to-image-generation.md) | create | Creates an image from text in DeepImage. |

### Processed Image

| Action | Operation | Description |
| --- | --- | --- |
| [Add Caption Overlay](actions/add-caption-overlay.md) | create | Creates an image with caption overlay in DeepImage. |
| [Auto Enhance Image Quality](actions/auto-enhance-image-quality.md) | create | Creates an auto-enhanced image in DeepImage. |
| [Clean Image Artifacts](actions/clean-image-artifacts.md) | create | Creates an artifact-cleaned image in DeepImage. |
| [Correct Exposure](actions/correct-exposure.md) | create | Creates an image with corrected exposure in DeepImage. |
| [Correct White Balance](actions/correct-white-balance.md) | create | Creates an image with corrected white balance in DeepImage. |
| [Deblur Image](actions/deblur-image.md) | create | Creates a deblurred image in DeepImage. |
| [Denoise Image](actions/denoise-image.md) | create | Creates a denoised image in DeepImage. |
| [Enhance Colors](actions/enhance-colors.md) | create | Creates an image with enhanced colors in DeepImage. |
| [Enhance Face Details](actions/enhance-face-details.md) | create | Creates an image with enhanced face details in DeepImage. |
| [Enhance Lighting](actions/enhance-lighting.md) | create | Creates an image with enhanced lighting in DeepImage. |
| [Prepare for Print](actions/prepare-for-print.md) | create | Creates a print-ready image in DeepImage. |
| [Process Image and Return Result](actions/process-image-and-return-result.md) | create | Processes an image and returns the result from DeepImage. |
| [Product Photo Unification](actions/product-photo-unification.md) | create | Creates a unified product photo in DeepImage. |
| [Remove Background (Auto)](actions/remove-background-auto.md) | create | Creates an image with background removed automatically in DeepImage. |
| [Remove Background (Human)](actions/remove-background-human.md) | create | Creates an image with human background removal in DeepImage. |
| [Remove Background (Item)](actions/remove-background-item.md) | create | Creates an image with item background removal in DeepImage. |
| [Replace Background with Backdrop Image](actions/replace-background-with-backdrop-image.md) | create | Creates an image with a backdrop background in DeepImage. |
| [Replace Background with Solid Color](actions/replace-background-with-solid-color.md) | create | Creates an image with a solid-color background in DeepImage. |
| [Resize to Exact Dimensions](actions/resize-to-exact-dimensions.md) | create | Creates a resized image to exact dimensions in DeepImage. |
| [Smart Content Crop](actions/smart-content-crop.md) | create | Creates a smart-cropped image in DeepImage. |
| [Upscale by Percentage](actions/upscale-by-percentage.md) | create | Creates an upscaled image by percentage in DeepImage. |

### Processing Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Completed Job](actions/delete-completed-job.md) | delete | Deletes a completed processing job from DeepImage. |
| [Get Processing Job Result](actions/get-processing-job-result.md) | read | Retrieves a completed processing job result from DeepImage. |
| [Queue Image Processing Job](actions/queue-image-processing-job.md) | create | Queues an image processing job in DeepImage. |

