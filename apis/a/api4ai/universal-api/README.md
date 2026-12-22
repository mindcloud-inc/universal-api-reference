# <img src="https://images.mindcloud.co/apps/icons/api4ai-icon_1776189026038.png" alt="api4ai logo" width="28" height="28"> api4ai: Universal API

API4AI provides computer vision and image-processing APIs for OCR, object detection, face analysis, background removal, brand recognition, image labelling, NSFW detection, virtual try-on, and related media analysis workloads.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/api4ai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://api4.ai
- **Vendor API docs:** https://api4.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get OCR API Version](actions/get-ocrapi-version.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-ocrapi-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Alcohol Recognition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Recognize Alcohol Content](actions/recognize-alcohol-content.md) | read | Recognizes alcohol labels from an image URL in api4ai. |
| [Recognize Alcohol Content from File](actions/recognize-alcohol-content-from-file.md) | read | Recognizes alcohol labels from an image file in api4ai. |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alcohol Recognition API Version](actions/get-alcohol-recognition-api-version.md) | read | Retrieves the alcohol recognition API version from api4ai. |
| [Get Background Removal API Version](actions/get-background-removal-api-version.md) | read | Retrieves the background removal API version from api4ai. |
| [Get Brand Recognition API Version](actions/get-brand-recognition-api-version.md) | read | Retrieves the brand recognition API version from api4ai. |
| [Get Face Analysis API Version](actions/get-face-analysis-api-version.md) | read | Retrieves the face analysis API version from api4ai. |
| [Get Fashion API Version](actions/get-fashion-api-version.md) | read | Retrieves the fashion API version from api4ai. |
| [Get Household Stuff API Version](actions/get-household-stuff-api-version.md) | read | Retrieves the household stuff API version from api4ai. |
| [Get Image Anonymization API Version](actions/get-image-anonymization-api-version.md) | read | Retrieves the image anonymization API version from api4ai. |
| [Get Image Labelling API Version](actions/get-image-labelling-api-version.md) | read | Retrieves the image labelling API version from api4ai. |
| [Get Image Upscale API Version](actions/get-image-upscale-api-version.md) | read | Retrieves the image upscale API version from api4ai. |
| [Get NSFW API Version](actions/get-nsfwapi-version.md) | read | Retrieves the NSFW API version from api4ai. |
| [Get Object Detection API Version](actions/get-object-detection-api-version.md) | read | Retrieves the object detection API version from api4ai. |
| [Get OCR API Version](actions/get-ocrapi-version.md) | read | Retrieves the OCR API version from api4ai. |
| [Get Virtual Try-On API Version](actions/get-virtual-try-on-api-version.md) | read | Retrieves the virtual try-on API version from api4ai. |
| [Get Wine Recognition API Version](actions/get-wine-recognition-api-version.md) | read | Retrieves the wine recognition API version from api4ai. |

### Background Removal Result

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Background](actions/remove-background.md) | read | Removes an image background from a URL in api4ai. |
| [Remove Background from File](actions/remove-background-from-file.md) | read | Removes an image background from a file in api4ai. |

### Brand Recognition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Recognize Brands](actions/recognize-brands.md) | read | Recognizes brands from an image URL in api4ai. |
| [Recognize Brands from File](actions/recognize-brands-from-file.md) | read | Recognizes brands from an image file in api4ai. |

### Car Background Removal Result

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Car Background](actions/remove-car-background.md) | read | Removes a car background from a URL in api4ai. |
| [Remove Car Background from File](actions/remove-car-background-from-file.md) | read | Removes a car background from a file in api4ai. |

### Face Analysis Result

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Face](actions/analyze-face.md) | read | Analyzes a face from an image URL in api4ai. |
| [Analyze Face from File](actions/analyze-face-from-file.md) | read | Analyzes a face from an image file in api4ai. |

### Fashion Analysis Result

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Fashion](actions/analyze-fashion.md) | read | Analyzes fashion items from an image URL in api4ai. |
| [Analyze Fashion from File](actions/analyze-fashion-from-file.md) | read | Analyzes fashion items from an image file in api4ai. |

### Household Stuff Recognition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Recognize Household Stuff](actions/recognize-household-stuff.md) | read | Recognizes household items from an image URL in api4ai. |
| [Recognize Household Stuff from File](actions/recognize-household-stuff-from-file.md) | read | Recognizes household items from an image file in api4ai. |

### Image Anonymization Result

| Action | Operation | Description |
| --- | --- | --- |
| [Anonymize Image](actions/anonymize-image.md) | read | Anonymizes an image from a URL in api4ai. |
| [Anonymize Image from File](actions/anonymize-image-from-file.md) | read | Anonymizes an image from a file in api4ai. |

### Image Labelling Result

| Action | Operation | Description |
| --- | --- | --- |
| [Label Image](actions/label-image.md) | read | Labels an image from a URL in api4ai. |
| [Label Image from File](actions/label-image-from-file.md) | read | Labels an image from a file in api4ai. |

### Image Upscale Result

| Action | Operation | Description |
| --- | --- | --- |
| [Upscale Image](actions/upscale-image.md) | read | Upscales an image from a URL in api4ai. |
| [Upscale Image from File](actions/upscale-image-from-file.md) | read | Upscales an image from a file in api4ai. |

### Mask Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Masks](actions/detect-masks.md) | read | Detects face masks from an image URL in api4ai. |
| [Detect Masks from File](actions/detect-masks-from-file.md) | read | Detects face masks from an image file in api4ai. |

### Nsfw Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect NSFW Content](actions/detect-nsfw-content.md) | read | Detects NSFW content from an image URL in api4ai. |
| [Detect NSFW Content from File](actions/detect-nsfw-content-from-file.md) | read | Detects NSFW content from an image file in api4ai. |

### Object Detection Result

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Objects](actions/detect-objects.md) | read | Detects objects from an image URL in api4ai. |
| [Detect Objects from File](actions/detect-objects-from-file.md) | read | Detects objects from an image file in api4ai. |

### Ocr Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Text with OCR](actions/extract-text-with-ocr.md) | read | Extracts text from an image URL in api4ai. |
| [Extract Text with OCR from File](actions/extract-text-with-ocr-from-file.md) | read | Extracts text from an image file in api4ai. |

### People Background Removal Result

| Action | Operation | Description |
| --- | --- | --- |
| [Remove People Background](actions/remove-people-background.md) | read | Removes a person's background from a URL in api4ai. |
| [Remove People Background from File](actions/remove-people-background-from-file.md) | read | Removes a person's background from a file in api4ai. |

### Virtual Try-on Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Virtual Try-On](actions/run-virtual-try-on.md) | read | Runs virtual try-on from person and apparel URLs in api4ai. |
| [Run Virtual Try-On from Files](actions/run-virtual-try-on-from-files.md) | read | Runs virtual try-on from person and apparel files in api4ai. |
| [Run Virtual Try-On with Person File and Apparel URL](actions/run-virtual-try-on-with-person-file-and-apparel-url.md) | read | Runs virtual try-on from a person file and apparel URL in api4ai. |
| [Run Virtual Try-On with Person URL and Apparel File](actions/run-virtual-try-on-with-person-url-and-apparel-file.md) | read | Runs virtual try-on from a person URL and apparel file in api4ai. |

### Wine Recognition Result

| Action | Operation | Description |
| --- | --- | --- |
| [Recognize Wine](actions/recognize-wine.md) | read | Recognizes wine labels from an image URL in api4ai. |
| [Recognize Wine from File](actions/recognize-wine-from-file.md) | read | Recognizes wine labels from an image file in api4ai. |

