# <img src="https://images.mindcloud.co/apps/icons/pull-requests_1777392703438.png" alt="24 Pull Requests logo" width="28" height="28"> 24 Pull Requests: Universal API

Browse open source holiday contributions and participants

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pullRequests/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://24pullrequests.com
- **Vendor API docs:** https://24pullrequests.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Contribution

| Action | Operation | Description |
| --- | --- | --- |
| [List Contributions](actions/list-contributions.md) | read | Retrieves contributions from 24 Pull Requests. |

### Contributions Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contributions Metadata](actions/get-contributions-metadata.md) | read | Retrieves contribution counts and total pages from 24 Pull Requests. |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation](actions/get-organisation.md) | read | Retrieves an organisation from 24 Pull Requests. |
| [List Organisations](actions/list-organisations.md) | read | Retrieves organisations from 24 Pull Requests. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves suggested projects from 24 Pull Requests. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from 24 Pull Requests. |
| [List Users](actions/list-users.md) | read | Retrieves users from 24 Pull Requests. |

