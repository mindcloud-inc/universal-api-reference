# <img src="https://images.mindcloud.co/apps/icons/iris-dfir-icon_1775845066120.png" alt="Iris Dfir logo" width="28" height="28"> Iris Dfir: Universal API

IRIS is an incident response and DFIR collaboration platform for managing cases, alerts, IOCs, assets, evidences, tasks, comments, and related response workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/irisDfir/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dfir-iris.org/
- **Vendor API docs:** https://docs.dfir-iris.org/latest/operations/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Cases](actions/list-cases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/irisDfir/actions/list-cases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read |  |
| [List Alerts Legacy](actions/list-alerts-legacy.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset](actions/create-asset.md) | create |  |
| [Delete Asset](actions/delete-asset.md) | delete |  |
| [Get Asset](actions/get-asset.md) | read |  |
| [List Assets](actions/list-assets.md) | read |  |
| [Update Asset](actions/update-asset.md) | update |  |

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Case](actions/create-case.md) | create |  |
| [Delete Case](actions/delete-case.md) | delete |  |
| [Get Case](actions/get-case.md) | read |  |
| [List Cases](actions/list-cases.md) | read |  |
| [Update Case](actions/update-case.md) | update |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Note Directories](actions/list-note-directories.md) | read |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Note](actions/add-note.md) | create |  |
| [Delete Note](actions/delete-note.md) | delete |  |
| [Get Note](actions/get-note.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

