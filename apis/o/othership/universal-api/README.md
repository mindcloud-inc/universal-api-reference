# <img src="https://images.mindcloud.co/apps/icons/othership_1775760469255.png" alt="Othership logo" width="28" height="28"> Othership: Universal API

Manage workplace bookings, visitors, and employee scheduling

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/othership/latest
- **Category:** Productivity / Scheduling
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://othership.com
- **Vendor API docs:** https://knowledge.othership.com/workplace-software-faq-admins?hsLang=en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/othership/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Othership. |
| [Get Group](actions/get-group.md) | read | Retrieves a specific group from Othership. |
| [List Groups](actions/list-groups.md) | read | Retrieves group records from Othership SCIM. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Othership. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Othership. |
| [Deactivate User](actions/deactivate-user.md) | update | Deactivates an existing user in Othership. |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from Othership. |
| [List Users](actions/list-users.md) | read | Retrieves user records from Othership SCIM. |
| [Reactivate User](actions/reactivate-user.md) | update | Reactivates an existing user in Othership. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Othership. |

