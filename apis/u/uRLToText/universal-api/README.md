# <img src="https://images.mindcloud.co/apps/icons/u-rlto-text_1778094647262.png" alt="URL to Text logo" width="28" height="28"> URL to Text: Universal API

Extract clean text, Markdown, or HTML from webpage and YouTube URLs using URLtoText.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uRLToText/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://urltotext.com/
- **Vendor API docs:** https://urltotext.com/documentation/api-docs/url-to-text/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Convert URL to Text](actions/convert-url-to-text.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uRLToText/actions/convert-url-to-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (1)

### Extracted Url Text

| Action | Operation | Description |
| --- | --- | --- |
| [Convert URL to Text](actions/convert-url-to-text.md) | read | Retrieves extracted webpage or YouTube content from URL to Text. |

