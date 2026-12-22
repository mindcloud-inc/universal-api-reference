# <img src="https://images.mindcloud.co/apps/icons/bacon-ipsum_1785420717434.png" alt="Bacon Ipsum logo" width="28" height="28"> Bacon Ipsum: Universal API

Generate Bacon Ipsum placeholder text as JSON paragraphs or sentences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/baconIpsum/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://baconipsum.com/
- **Vendor API docs:** https://baconipsum.com/json-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Bacon Ipsum](actions/generate-bacon-ipsum.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baconIpsum/actions/generate-bacon-ipsum/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Bacon Ipsum Text

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Bacon Ipsum](actions/generate-bacon-ipsum.md) | read |  |

