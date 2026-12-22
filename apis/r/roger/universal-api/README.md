# <img src="https://images.mindcloud.co/apps/icons/roger_1775660154267.png" alt="Roger logo" width="28" height="28"> Roger: Universal API

Manage contacts, organizations, tasks, tags, lists, and webhooks in RogerRoger

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/roger/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rogerroger.io
- **Vendor API docs:** https://developer.rogerroger.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roger/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Delete Organization](actions/delete-organization.md) | delete |  |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |
| [Update Organization](actions/update-organization.md) | update |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Delete Person](actions/delete-person.md) | delete |  |
| [Get Person](actions/get-person.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [Update Person](actions/update-person.md) | update |  |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create |  |
| [Delete Segment](actions/delete-segment.md) | delete |  |
| [Get Segment](actions/get-segment.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |
| [Update Segment](actions/update-segment.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |

