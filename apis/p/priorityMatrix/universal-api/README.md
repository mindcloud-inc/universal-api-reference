# <img src="https://images.mindcloud.co/apps/icons/priority-matrix_1777911429693.png" alt="Priority Matrix logo" width="28" height="28"> Priority Matrix: Universal API

Manage projects, tasks, collaborators, and quadrant priorities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/priorityMatrix/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sync.appfluence.com
- **Vendor API docs:** https://sync.appfluence.com/developer/guide/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Priority Matrix. |

### Account Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Members](actions/list-account-members.md) | read | Retrieves account members from Priority Matrix. |

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read | Retrieves Priority Matrix collaborators for the current user. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Comment](actions/add-item-comment.md) | create | Creates a new comment on a Priority Matrix item. |

### Inbox Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbox Items](actions/list-inbox-items.md) | read | Retrieves inbox items from Priority Matrix. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Item](actions/create-inbox-item.md) | create | Creates a new inbox item in Priority Matrix. |
| [Create Project Item](actions/create-project-item.md) | create | Creates a new item in a Priority Matrix project. |
| [Find Items By Date](actions/find-items-by-date.md) | read | Finds Priority Matrix items by creation date. |
| [Find Items By Tag](actions/find-items-by-tag.md) | read | Finds Priority Matrix items by tag. |
| [Get Item](actions/get-item.md) | read | Retrieves a Priority Matrix item by ID. |
| [List Completed Project Items](actions/list-completed-project-items.md) | read | Retrieves completed items from a Priority Matrix project. |
| [List Items](actions/list-items.md) | read | Retrieves items from your Priority Matrix workspace. |
| [List Project Items](actions/list-project-items.md) | read | Retrieves items from a Priority Matrix project. |
| [List Project Items By Quadrant](actions/list-project-items-by-quadrant.md) | read | Retrieves project items from Priority Matrix by quadrant. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Priority Matrix. |
| [Update Item Notes](actions/update-item-notes.md) | update | Updates item notes in Priority Matrix. |

### Item Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Comments](actions/list-item-comments.md) | read | Retrieves comments for a Priority Matrix item. |

### Item Follower

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Followers](actions/list-item-followers.md) | read | Retrieves followers for a Priority Matrix item. |

### Item Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Item Summaries](actions/list-project-item-summaries.md) | read | Retrieves item summaries from a Priority Matrix project. |

### Item Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Tags](actions/list-item-tags.md) | read | Retrieves tags for a Priority Matrix item. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Priority Matrix. |
| [Find Projects By Creation Date](actions/find-projects-by-creation-date.md) | read | Finds Priority Matrix projects by creation date. |
| [Find Projects By Schedule Date](actions/find-projects-by-schedule-date.md) | read | Finds Priority Matrix projects by schedule date. |
| [Find Projects By Tag](actions/find-projects-by-tag.md) | read | Finds Priority Matrix projects by tag. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Priority Matrix by IDD. |
| [List Active Projects](actions/list-active-projects.md) | read | Retrieves active projects from Priority Matrix. |

### Project Owner

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Owners](actions/list-project-owners.md) | read | Retrieves owners for a Priority Matrix project. |

### Project Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves tags for a Priority Matrix project. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Tag](actions/add-item-tag.md) | create | Adds a tag to a Priority Matrix item. |
| [Add Project Tag](actions/add-project-tag.md) | create | Adds a tag to a Priority Matrix project. |
| [Remove Item Tag](actions/remove-item-tag.md) | delete | Removes a tag from a Priority Matrix item. |
| [Remove Project Tag](actions/remove-project-tag.md) | delete | Removes a tag from a Priority Matrix project. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current Priority Matrix user profile. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Priority Matrix by ID. |
| [List Users](actions/list-users.md) | read | Retrieves user records from Priority Matrix. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Webhook](actions/create-project-webhook.md) | create | Creates a webhook for a Priority Matrix project. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Priority Matrix. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Priority Matrix. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from Priority Matrix. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Priority Matrix. |

