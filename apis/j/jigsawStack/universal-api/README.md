# <img src="https://images.mindcloud.co/apps/icons/images_1775056519969.jpeg" alt="JigsawStack logo" width="28" height="28"> JigsawStack: Universal API

Generate, search, scrape, and analyze multimodal content with AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jigsawStack/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jigsawstack.com
- **Vendor API docs:** https://jigsawstack.com/docs/api-reference/all-models

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Search Suggestions](actions/get-search-suggestions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/get-search-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "What is the capital"
  }
}'
```

## Actions (31)

### Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Dataset](actions/classify-dataset.md) | read |  |

### Embedding

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Embedding](actions/generate-embedding.md) | read |  |
| [Generate Embedding v2](actions/generate-embedding-v2.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete |  |
| [Retrieve File](actions/retrieve-file.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### Html Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert HTML to Target Format](actions/convert-html-to-target-format.md) | read |  |

### Image Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | read |  |

### Image Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Image Text](actions/translate-image-text.md) | read |  |

### Nsfw Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Detect NSFW Content](actions/detect-nsfw-content.md) | read |  |

### Object Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Objects](actions/detect-objects.md) | read |  |

### Ocr

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Text with vOCR](actions/extract-text-with-vocr.md) | read |  |

### Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Predict Time Series](actions/predict-time-series.md) | read |  |

### Profanity Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Profanity](actions/detect-profanity.md) | read |  |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create |  |
| [Delete Prompt](actions/delete-prompt.md) | delete |  |
| [Get Prompt](actions/get-prompt.md) | read |  |
| [List Prompts](actions/list-prompts.md) | read |  |
| [Run Prompt Direct](actions/run-prompt-direct.md) | read |  |
| [Run Saved Prompt](actions/run-saved-prompt.md) | read |  |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Suggestions](actions/get-search-suggestions.md) | read |  |
| [Run Deep Research](actions/run-deep-research.md) | read |  |
| [Search the Web](actions/search-the-web.md) | read |  |

### Sentiment Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Sentiment](actions/analyze-sentiment.md) | read |  |

### Spam Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Spam](actions/detect-spam.md) | read |  |

### Spell Check

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Spelling Errors](actions/detect-spelling-errors.md) | read |  |

### Sql Query

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text to SQL](actions/convert-text-to-sql.md) | read |  |

### Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Text](actions/summarize-text.md) | read |  |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Transcribe Audio](actions/transcribe-audio.md) | read |  |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | read |  |

### Web Scrape

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Web Page with AI](actions/scrape-web-page-with-ai.md) | read |  |

