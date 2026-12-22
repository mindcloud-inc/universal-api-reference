# <img src="https://images.mindcloud.co/apps/icons/sweet-process_1774459695960.png" alt="SweetProcess logo" width="28" height="28"> SweetProcess: Universal API

Manage procedures, tasks, teammates, and process documentation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sweetProcess/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sweetprocess.com
- **Vendor API docs:** https://www.sweetprocess.com/kb/8LBTequD/article/L4CaqHMav/interim-api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Procedures](actions/list-procedures.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sweetProcess/actions/list-procedures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitation](actions/create-invitation.md) | create | Creates a new invitation in SweetProcess. |

### Procedure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Procedure](actions/get-procedure.md) | read | Retrieves a procedure from SweetProcess. |
| [List Procedures](actions/list-procedures.md) | read | Retrieves procedures from SweetProcess. |

### Taskinstance

| Action | Operation | Description |
| --- | --- | --- |
| [List Taskinstances](actions/list-taskinstances.md) | read | Retrieves task instances from SweetProcess. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create |  |
| [Delete Team](actions/delete-team.md) | delete |  |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new teammate in SweetProcess. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing teammate from SweetProcess. |
| [List Users](actions/list-users.md) | read | Retrieves users from SweetProcess. |
| [Update User](actions/update-user.md) | update | Updates an existing teammate in SweetProcess. |

