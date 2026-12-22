# <img src="https://images.mindcloud.co/apps/icons/a-itextraction_1774297336082.png" alt="AI Textraction logo" width="28" height="28"> AI Textraction: Universal API

Extract custom user-defined entities from unstructured text with AI-powered parsing.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aITextraction/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.textraction.ai/
- **Vendor API docs:** https://rapidapi.com/textractionai/api/ai-textraction/details

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Extract Data](actions/extract-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITextraction/actions/extract-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "entities": {}
  }
}'
```

## Actions (1)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data](actions/extract-data.md) | read | Extracts user-defined entities from unstructured text with AI Textraction. |

