# <img src="https://images.mindcloud.co/apps/icons/yes-no_1785359543222.png" alt="Yes/No logo" width="28" height="28"> Yes/No: Universal API

Get random or forced yes/no/maybe decisions with a GIF image URL.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yesNo/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://yesno.wtf/
- **Vendor API docs:** https://yesno.wtf/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Answer](actions/get-answer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yesNo/actions/get-answer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Decision

| Action | Operation | Description |
| --- | --- | --- |
| [Get Answer](actions/get-answer.md) | read |  |

