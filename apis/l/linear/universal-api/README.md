# <img src="https://images.mindcloud.co/apps/icons/linear_1771369933988.png" alt="Linear logo" width="28" height="28"> Linear: Universal API

Manage issues, plan projects, track cycles, and ship product faster.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linear/latest
- **Category:** Productivity / Project Management
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** http://linear.app/
- **Vendor API docs:** https://linear.app/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linear/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Linear. |
| [Query](actions/query.md) | read | Makes an authenticated raw GraphQL request to Linear. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Create Linear Issue. |
| [List Issues](actions/list-issues.md) | read | Search Linear Issues. |
| [Update Issue](actions/update-issue.md) | read | Update Linear Issue. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Linear. |

