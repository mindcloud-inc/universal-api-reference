# <img src="https://images.mindcloud.co/apps/icons/jostle_1774893703504.png" alt="Jostle logo" width="28" height="28"> Jostle: Universal API

Connect employees, share updates, and find workplace information

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jostle/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jostle.me
- **Vendor API docs:** https://api.jostle.me/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Enterprise Users](actions/list-enterprise-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jostle/actions/list-enterprise-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Create Tasks for Many Assignees](actions/create-tasks-for-many-assignees.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### Task Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Comment on Task](actions/comment-on-task.md) | create |  |
| [List Task Comments](actions/list-task-comments.md) | read |  |

### Task Comment Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Attach File to Task Comment](actions/attach-file-to-task-comment.md) | create |  |

### Task Preset

| Action | Operation | Description |
| --- | --- | --- |
| [List Presets](actions/list-presets.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Enterprise Users](actions/list-enterprise-users.md) | read |  |

### User Task Status

| Action | Operation | Description |
| --- | --- | --- |
| [Set User Status](actions/set-user-status.md) | update |  |

