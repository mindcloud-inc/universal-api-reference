# <img src="https://images.mindcloud.co/apps/icons/autentique-logo_1776705435203.png" alt="Autentique logo" width="28" height="28"> Autentique: Universal API

Autentique is an electronic signature platform for creating, sending, signing, and managing documents through its public GraphQL API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/autentique/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.autentique.com.br/en
- **Vendor API docs:** https://docs.autentique.com.br/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Current User](actions/fetch-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves a list of folders from Autentique. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Organization](actions/get-current-organization.md) | read | Retrieves the current organization from Autentique. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Autentique. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Current User](actions/fetch-current-user.md) | read | Retrieves the current user from Autentique. |

