# <img src="https://images.mindcloud.co/apps/icons/swit_1774468463938.png" alt="Swit logo" width="28" height="28"> Swit: Universal API

Connect Swit workspaces to manage teams, users, and messaging through the official Swit APIs and app-install OAuth flow.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/swit/latest
- **Category:** Communication / Team Messaging
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://swit.io
- **Vendor API docs:** https://tech-support.swit.io/books/swit-java-development-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swit/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in Swit. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Add Users To Team](actions/add-users-to-team.md) | update | Adds users to a team in Swit. |
| [Create Team](actions/create-team.md) | create | Creates a new team in Swit. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams and member IDs from Swit. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Swit. |
| [List Users](actions/list-users.md) | read | Retrieves users from Swit with paginated results. |

