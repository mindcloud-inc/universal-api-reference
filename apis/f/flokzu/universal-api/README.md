# <img src="https://images.mindcloud.co/apps/icons/flokzu_1775220765277.png" alt="Flokzu logo" width="28" height="28"> Flokzu: Universal API

Flokzu API integration for process instances, database records, user management, and commons.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flokzu/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flokzu.com/
- **Vendor API docs:** https://flokzu.docs.apiary.io/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Echo](actions/echo.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Add Record](actions/add-record.md) | create |  |
| [Get Record](actions/get-record.md) | read |  |
| [List Records](actions/list-records.md) | read |  |
| [Update Record](actions/update-record.md) | update |  |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Send New User Invitation](actions/send-new-user-invitation.md) | create |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Process Instance](actions/create-process-instance.md) | create |  |
| [Echo](actions/echo.md) | read |  |
| [Get Process Instance](actions/get-process-instance.md) | read |  |
| [List Assignees](actions/list-assignees.md) | read |  |
| [Operations](actions/operations.md) | read |  |
| [Update Process Instance](actions/update-process-instance.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Role](actions/add-user-role.md) | update |  |
| [Delete User Account](actions/delete-user-account.md) | delete |  |
| [List User Roles](actions/list-user-roles.md) | read |  |
| [Remove User Role](actions/remove-user-role.md) | update |  |

