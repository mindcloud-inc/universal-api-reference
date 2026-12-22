# <img src="https://mindcloud.imgix.net/apps/icons/coordinatehq_1770211212666.png" alt="CoordinateHQ logo" width="28" height="28"> CoordinateHQ: Universal API

CoordinateHQ through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coordinateHQ/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download Task File](actions/download-task-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "task_id": "string",
    "file_id": "string"
  }
}'
```

## Actions (12)

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity](actions/list-entity.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Group](actions/list-project-group.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Add Organization Stakeholder](actions/add-organization-stakeholder.md) | create |  |
| [Add Project to Organization](actions/add-project-to-organization.md) | create |  |
| [Create Organization](actions/create-organization.md) | create |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [List Projects](actions/list-projects.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Task File](actions/attach-task-file.md) | create |  |
| [Download Task File](actions/download-task-file.md) | read |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |

