# <img src="https://images.mindcloud.co/apps/icons/winston-ai_1774641791427.png" alt="Winston AI logo" width="28" height="28"> Winston AI: Universal API

Detect AI text, plagiarism, facts, images, and text similarity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/winstonAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gowinston.ai
- **Vendor API docs:** https://docs.gowinston.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Compare Text](actions/compare-text.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstText": "Text to compare against the second input",
    "secondText": "Second text to compare"
  }
}'
```

## Actions (5)

### Ai Image Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect AI Image](actions/detect-ai-image.md) | read |  |

### Ai Text Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect AI Text](actions/detect-ai-text.md) | read |  |

### Fact Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Facts](actions/check-facts.md) | read |  |

### Plagiarism Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Check Plagiarism](actions/check-plagiarism.md) | read |  |

### Text Comparison

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Text](actions/compare-text.md) | read |  |

