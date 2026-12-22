# <img src="https://images.mindcloud.co/apps/icons/post-bin_1775829058100.png" alt="PostBin logo" width="28" height="28"> PostBin: Universal API

Capture and inspect temporary HTTP request bins with the public PostBin API for webhook and request testing.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postBin/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.postb.in
- **Vendor API docs:** https://www.postb.in/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bin](actions/get-bin.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postBin/actions/get-bin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "binId": "string"
  }
}'
```

## Actions (5)

### Bin

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bin](actions/create-bin.md) | create | Creates a new PostBin bin. |
| [Delete Bin](actions/delete-bin.md) | delete | Deletes a PostBin bin and its requests. |
| [Get Bin](actions/get-bin.md) | read | Retrieves a PostBin bin by ID. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request](actions/get-request.md) | read | Retrieves a stored request from a PostBin bin. |
| [Shift Request](actions/shift-request.md) | read | Retrieves and removes the oldest request from a PostBin bin. |

