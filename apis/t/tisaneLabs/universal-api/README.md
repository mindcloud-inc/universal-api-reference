# <img src="https://images.mindcloud.co/apps/icons/tisane-labs-icon_1776699184091.png" alt="Tisane Labs logo" width="28" height="28"> Tisane Labs: Universal API

Tisane Labs provides multilingual text analysis, content moderation, language detection, semantic similarity, translation, and language model lookup APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tisaneLabs/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tisane.ai
- **Vendor API docs:** https://docs.tisane.ai/apis/tisane-api-short

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Languages](actions/list-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Detected Language

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Language](actions/detect-language.md) | read | Detects input language in Tisane Labs. |

### Entity Comparison

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Entities](actions/compare-entities.md) | read | Compares named entities in Tisane Labs. |

### Extracted Text

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Text](actions/extract-text.md) | read | Extracts plain text from HTML in Tisane Labs. |

### Inflection

| Action | Operation | Description |
| --- | --- | --- |
| [List Inflected Forms](actions/list-inflected-forms.md) | read | Retrieves inflected forms from Tisane Labs. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves supported languages from Tisane Labs. |

### Text Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Text](actions/analyze-text.md) | read | Analyzes input text in Tisane Labs. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Translate Text](actions/translate-text.md) | read | Translates input text in Tisane Labs. |

