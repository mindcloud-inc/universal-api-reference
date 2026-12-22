# <img src="https://images.mindcloud.co/apps/icons/logo-app-icon-1_1774720318704.png" alt="Cirra logo" width="28" height="28"> Cirra: Universal API

Chat with apps, reuse skills, create triggers, and automate work.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cirra/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.mindcloud.co

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Threads](actions/list-threads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cirra/actions/list-threads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Apps](actions/get-user-apps.md) | read | Retrieves connected app records from Cirra. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Connection](actions/delete-connection.md) | delete | Deletes a Cirra connection by credential ID. |
| [List Connections](actions/list-connections.md) | read | Retrieves Cirra connections for the authenticated user. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Members](actions/invite-members.md) | create | Invites members to the authenticated Cirra company. |
| [List Members](actions/list-members.md) | read | Retrieves company member records from Cirra. |
| [Remove Member](actions/remove-member.md) | delete | Deletes a Cirra member by user ID. |
| [Set Member Role](actions/set-member-role.md) | update | Updates a Cirra member role by user ID. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Thread Message](actions/send-thread-message.md) | create | Adds a message to a Cirra thread and starts a run. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in Cirra. |
| [Delete Role](actions/delete-role.md) | delete | Deletes a role from Cirra by role ID. |
| [List Roles](actions/list-roles.md) | read | Retrieves company role records from Cirra. |

### Role Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Set Global Role Permissions](actions/set-global-role-permissions.md) | update |  |
| [Set Role App Permissions](actions/set-role-app-permissions.md) | update |  |
| [Set Role Model Permissions](actions/set-role-model-permissions.md) | update |  |

### Role Permission Coverage

| Action | Operation | Description |
| --- | --- | --- |
| [List Role App Permissions](actions/list-role-app-permissions.md) | read |  |
| [List Role Model Permissions](actions/list-role-model-permissions.md) | read |  |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read | Retrieves synced user settings from Cirra. |
| [Update Settings](actions/update-settings.md) | update | Updates synced user settings in Cirra. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Thread](actions/archive-thread.md) | update | Archives an existing Cirra thread by thread ID. |
| [Clear Thread Messages](actions/clear-thread-messages.md) | update | Clears all messages from a Cirra thread. |
| [Create Thread](actions/create-thread.md) | create | Creates a Cirra thread and starts its initial run. |
| [List Threads](actions/list-threads.md) | read | Retrieves Cirra threads for the authenticated user. |
| [Get Thread](actions/read-thread.md) | read | Retrieves a Cirra thread by thread ID. |
| [Unarchive Thread](actions/unarchive-thread.md) | update | Restores an archived Cirra thread by thread ID. |

