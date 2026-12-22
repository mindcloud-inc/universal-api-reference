# <img src="https://images.mindcloud.co/apps/icons/urban-dictionary_1785426415085.png" alt="Urban Dictionary logo" width="28" height="28"> Urban Dictionary: Universal API

Look up community-submitted slang definitions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/urbanDictionary/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.urbandictionary.com
- **Vendor API docs:** https://api.urbandictionary.com/v0/define

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Look Up Definitions](actions/look-up-definitions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "e.g., yeet"
  }
}'
```

## Actions (1)

### Definition Results

| Action | Operation | Description |
| --- | --- | --- |
| [Look Up Definitions](actions/look-up-definitions.md) | read |  |

