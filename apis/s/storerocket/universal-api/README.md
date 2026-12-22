# <img src="https://images.mindcloud.co/apps/icons/storerocket_1776270407841.png" alt="Storerocket logo" width="28" height="28"> Storerocket: Universal API

StoreRocket is a hosted store locator platform. This app wraps the verified StoreRocket REST API for account info, project listing, and location CRUD.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/storerocket/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://storerocket.io
- **Vendor API docs:** https://storerocket.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storerocket/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Delete Location](actions/delete-location.md) | delete |  |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |

