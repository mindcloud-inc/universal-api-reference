# <img src="https://images.mindcloud.co/apps/icons/tayl-square-icon_1775582027427.png" alt="TAYL logo" width="28" height="28"> TAYL: Universal API

Turn websites and text content into spoken audio tales and podcast-ready listening items through the TAYL backend.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tAYL/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tayl.app
- **Vendor API docs:** https://my.tayl.app/create/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tales](actions/list-tales.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAYL/actions/list-tales/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tale From Text](actions/create-tale-from-text.md) | create |  |
| [Create Tale From URL](actions/create-tale-from-url.md) | create |  |
| [List Tales](actions/list-tales.md) | read |  |

