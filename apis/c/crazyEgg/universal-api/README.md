# <img src="https://images.mindcloud.co/apps/icons/images-3_1774554847204.png" alt="Crazy Egg logo" width="28" height="28"> Crazy Egg: Universal API

Crazy Egg snapshot management and conversion tracking wrapper.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crazyEgg/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.crazyegg.com/
- **Vendor API docs:** https://support.crazyegg.com/knowledge-base/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate API Signature](actions/authenticate-api-signature.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crazyEgg/actions/authenticate-api-signature/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Status](actions/check-api-status.md) | read |  |

### Conversion Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Conversion](actions/track-conversion.md) | create |  |

### Signature Request

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate API Signature](actions/authenticate-api-signature.md) | read |  |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Snapshot](actions/create-snapshot.md) | create |  |
| [Get Snapshot](actions/get-snapshot.md) | read |  |
| [Restart Snapshot](actions/restart-snapshot.md) | update |  |
| [Stop Snapshot](actions/stop-snapshot.md) | update |  |
| [Update Snapshot](actions/update-snapshot.md) | update |  |

### Snapshots

| Action | Operation | Description |
| --- | --- | --- |
| [List Snapshots](actions/list-snapshots.md) | read |  |

