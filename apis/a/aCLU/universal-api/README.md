# <img src="https://images.mindcloud.co/apps/icons/a-clu_1776357935597.png" alt="ACLU logo" width="28" height="28"> ACLU: Universal API

ACLU update-app persistence probe

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aCLU/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thetorturedatabase.org
- **Vendor API docs:** https://www.thetorturedatabase.org/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Node By NID](actions/get-node-by-nid.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nid": 1
  }
}'
```

## Actions (3)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Nodes By Type](actions/list-nodes-by-type.md) | read | Retrieves Torture Database nodes by content type. |
| [Search Nodes](actions/search-nodes.md) | read | Finds Torture Database nodes by keyword and filters. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node By NID](actions/get-node-by-nid.md) | read | Retrieves a Torture Database node by numeric ID. |

