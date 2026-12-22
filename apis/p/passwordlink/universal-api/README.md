# <img src="https://images.mindcloud.co/apps/icons/passwordlink_1776713057446.png" alt="Password.link logo" width="28" height="28"> Password.link: Universal API

Password.link API wrapper for encrypted one-time secrets and secret requests.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/passwordlink/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://password.link/en
- **Vendor API docs:** https://password.link/en/p/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Secrets](actions/list-secrets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passwordlink/actions/list-secrets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secret](actions/create-secret.md) | create |  |
| [Delete Secret](actions/delete-secret.md) | delete |  |
| [List Secrets](actions/list-secrets.md) | read |  |
| [View Secret](actions/view-secret.md) | read |  |

### Secret Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secret Request](actions/create-secret-request.md) | create |  |
| [Delete Secret Request](actions/delete-secret-request.md) | delete |  |
| [List Secret Requests](actions/list-secret-requests.md) | read |  |

