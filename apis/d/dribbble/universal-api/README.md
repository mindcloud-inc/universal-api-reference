# <img src="https://images.mindcloud.co/apps/icons/dribbble_1775768266470.png" alt="Dribbble logo" width="28" height="28"> Dribbble: Universal API

Manage Dribbble profile, shots, projects, attachments, and jobs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dribbble/latest
- **Category:** Marketing / Social Media
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dribbble.com
- **Vendor API docs:** https://developer.dribbble.com/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dribbble/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shot Attachment](actions/create-shot-attachment.md) | create |  |
| [Delete Shot Attachment](actions/delete-shot-attachment.md) | delete |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [List User Projects](actions/list-user-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Shot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shot](actions/create-shot.md) | create |  |
| [Delete Shot](actions/delete-shot.md) | delete |  |
| [Get Shot](actions/get-shot.md) | read |  |
| [List User Shots](actions/list-user-shots.md) | read |  |
| [Update Shot](actions/update-shot.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

