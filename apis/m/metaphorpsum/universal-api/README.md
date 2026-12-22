# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423657941.png" alt="Metaphorpsum logo" width="28" height="28"> Metaphorpsum: Universal API

Generate Metaphorpsum placeholder paragraphs or sentences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/metaphorpsum/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lorum.casjay.vercel.app/
- **Vendor API docs:** https://lorum.casjay.vercel.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Metaphor Paragraphs](actions/get-metaphor-paragraphs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paragraphCount": 1
  }
}'
```

## Actions (2)

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metaphor Paragraphs](actions/get-metaphor-paragraphs.md) | read |  |
| [Get Metaphor Sentences](actions/get-metaphor-sentences.md) | read |  |

