# <img src="https://images.mindcloud.co/apps/icons/bitport_1776701868356.png" alt="Bitport logo" width="28" height="28"> Bitport: Universal API

Manage cloud files, folders, streams, and transfers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bitport/latest
- **Category:** Content & Files / Storage
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bitport.io
- **Vendor API docs:** https://bitport.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitport/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates a Bitport access token from an access code. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the currently authenticated Bitport user. |

