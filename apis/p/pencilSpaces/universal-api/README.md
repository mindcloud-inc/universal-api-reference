# <img src="https://images.mindcloud.co/apps/icons/favicon-2_1774976491989.png" alt="Pencil Spaces logo" width="28" height="28"> Pencil Spaces: Universal API

Manage learning spaces, events, attendance, recordings, and transcripts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pencilSpaces/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pencilspaces.com/
- **Vendor API docs:** https://api.pencilspaces.com/guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Custom Attributes](actions/list-custom-attributes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/list-custom-attributes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Attributes

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Attributes](actions/list-custom-attributes.md) | read |  |

### Audit Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit History](actions/get-audit-history.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Delete Event](actions/delete-event.md) | delete |  |
| [Get Event](actions/get-event.md) | read |  |
| [Update Event](actions/update-event.md) | update |  |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Recordings](actions/list-space-recordings.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Session](actions/delete-session.md) | delete |  |
| [End Ongoing Session](actions/end-ongoing-session.md) | update |  |
| [Get Session](actions/get-session.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [List Sessions](actions/list-sessions.md) | read |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create |  |
| [Delete Space](actions/delete-space.md) | delete |  |
| [Get Space](actions/get-space.md) | read |  |
| [Update Space](actions/update-space.md) | update |  |
| [Update Space User Roles](actions/update-space-user-roles.md) | update |  |

### Space Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Space Settings](actions/update-space-settings.md) | update |  |

### Spaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read |  |

