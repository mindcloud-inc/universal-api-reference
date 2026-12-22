# <img src="https://images.mindcloud.co/apps/icons/id-pd-8vrqt-logos_1773941902961.png" alt="Userback logo" width="28" height="28"> Userback: Universal API

Userback is a product feedback and bug reporting platform for collecting, managing, and acting on customer feedback.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/userback/latest
- **Category:** Support / Customer Success
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://userback.io
- **Vendor API docs:** https://docs.userback.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create | Creates a new feedback item in Userback. |
| [Delete Feedback](actions/delete-feedback.md) | delete | Deletes a Userback feedback item. |
| [Get Feedback](actions/get-feedback.md) | read | Retrieves a Userback feedback item by ID. |
| [List Feedbacks](actions/list-feedbacks.md) | read | Lists the feedback items available in Userback. |
| [Update Feedback](actions/update-feedback.md) | update | Updates a Userback feedback item. |

### Feedback Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback Comment](actions/create-feedback-comment.md) | create | Creates a comment on a Userback feedback item. |
| [Delete Feedback Comment](actions/delete-feedback-comment.md) | delete | Deletes a Userback feedback comment. |
| [Get Feedback Comment](actions/get-feedback-comment.md) | read | Retrieves a Userback feedback comment by ID. |
| [List Feedback Comments](actions/list-feedback-comments.md) | read | Lists the comments for Userback feedback items. |
| [Update Feedback Comment](actions/update-feedback-comment.md) | update | Updates a Userback feedback comment. |

### Feedback Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback Screenshot](actions/create-feedback-screenshot.md) | create | Creates a screenshot for a Userback feedback item. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a Userback member by ID. |
| [List Members](actions/list-members.md) | read | Lists the members available in Userback. |
| [Update Member](actions/update-member.md) | update | Updates a Userback member. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a Userback project by ID. |
| [List Projects](actions/list-projects.md) | read | Lists the projects available in Userback. |
| [Update Project](actions/update-project.md) | update | Updates a Userback project. |

### Session Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Recording](actions/get-session-recording.md) | read | Retrieves a Userback session recording by ID. |
| [List Session Recordings](actions/list-session-recordings.md) | read | Lists the session recordings available in Userback. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Userback. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes a workflow from Userback. |
| [List Workflows](actions/list-workflows.md) | read | Lists the workflows available in Userback. |
| [Update Workflow](actions/update-workflow.md) | update | Updates a workflow in Userback. |

