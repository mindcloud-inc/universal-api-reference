# <img src="https://images.mindcloud.co/apps/icons/happy-scribe_1773852254761.png" alt="HappyScribe logo" width="28" height="28"> HappyScribe: Universal API

HappyScribe API integration for uploads, transcription orders, exports, translations, glossaries, and style guides.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/happyScribe/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.happyscribe.com
- **Vendor API docs:** https://dev.happyscribe.com/sections/product/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Signed URL](actions/get-signed-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/get-signed-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "my_media.mp3"
  }
}'
```

## Actions (12)

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Export](actions/create-export.md) | create | Creates a new export in HappyScribe. |
| [Retrieve Export](actions/retrieve-export.md) | read | Retrieves an export from HappyScribe. |

### Glossary

| Action | Operation | Description |
| --- | --- | --- |
| [List Glossaries](actions/list-glossaries.md) | read | Retrieves glossaries from HappyScribe. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Order](actions/confirm-order.md) | update | Confirms an order in HappyScribe. |
| [Create Transcription or Subtitling Order](actions/create-transcription-or-subtitling-order.md) | create | Creates a transcription or subtitling order in HappyScribe. |
| [Create Translation Order](actions/create-translation-order.md) | create | Creates a translation order in HappyScribe. |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an order from HappyScribe. |

### Style Guide

| Action | Operation | Description |
| --- | --- | --- |
| [List Style Guides](actions/list-style-guides.md) | read | Retrieves style guides from HappyScribe. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transcription](actions/delete-transcription.md) | delete | Deletes a transcription from HappyScribe. |
| [List Transcriptions](actions/list-transcriptions.md) | read | Retrieves transcriptions from HappyScribe. |
| [Retrieve Transcription](actions/retrieve-transcription.md) | read | Retrieves a transcription from HappyScribe. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signed URL](actions/get-signed-url.md) | read | Retrieves a signed upload URL from HappyScribe. |

