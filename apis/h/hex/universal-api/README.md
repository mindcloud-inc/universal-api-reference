# <img src="https://images.mindcloud.co/apps/icons/hex-icon_1775576355519.png" alt="Hex logo" width="28" height="28"> Hex: Universal API

Manage Hex projects, runs, sharing, groups, and collections

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hex/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hex.tech
- **Vendor API docs:** https://learn.hex.tech/docs/api-integrations/api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hex/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create |  |
| [Get Collection](actions/get-collection.md) | read |  |
| [List Collections](actions/list-collections.md) | read |  |
| [Update Collection](actions/update-collection.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Project Run](actions/cancel-project-run.md) | delete |  |
| [Create Presigned Embed URL](actions/create-presigned-embed-url.md) | create |  |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Run](actions/get-project-run.md) | read |  |
| [List Project Runs](actions/list-project-runs.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Run Project](actions/run-project.md) | create |  |
| [Update Project](actions/update-project.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

