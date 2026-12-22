# <img src="https://images.mindcloud.co/apps/icons/streak_1773236115335.png" alt="Streak logo" width="28" height="28"> Streak: Universal API

Manage sales pipelines and customer relationships in Gmail

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/streak/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.streak.com
- **Vendor API docs:** https://streak.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streak/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Box

| Action | Operation | Description |
| --- | --- | --- |
| [Create Box](actions/create-box.md) | create | Creates a new box in Streak. |
| [Get Box](actions/get-box.md) | read | Retrieves a box from Streak. |
| [Get multiple boxes](actions/get-multiple-boxes.md) | read | Retrieves multiple boxes from a Streak pipeline. |
| [List Pipeline Boxes](actions/list-pipeline-boxes.md) | read | Retrieves boxes from a Streak pipeline. |
| [Update Box](actions/update-box.md) | update | Updates an existing box in Streak. |

### Box Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Boxes By Name](actions/search-boxes-by-name.md) | read | Finds boxes in Streak by exact name. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Streak. |
| [List Box Comments](actions/list-box-comments.md) | read | Retrieves comments for a box in Streak. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Streak. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Streak. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Streak. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get or Create Organization](actions/get-or-create-organization.md) | create | Finds an organization in Streak, or creates one if needed. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Streak. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Streak. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from Streak. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Streak. |

### Pipeline Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Fields](actions/list-pipeline-fields.md) | read | Retrieves pipeline fields from Streak. |

### Pipeline Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Stages](actions/list-pipeline-stages.md) | read | Retrieves pipeline stages from Streak. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Boxes, Contacts, and Organizations](actions/search-boxes-contacts-and-organizations.md) | read | Finds boxes, contacts, and organizations in Streak by query. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Streak. |
| [List Box Tasks](actions/list-box-tasks.md) | read | Retrieves tasks for a box in Streak. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Streak. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List Box Threads](actions/list-box-threads.md) | read | Retrieves threads for a box in Streak. |

### Timeline Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Box Timeline](actions/get-box-timeline.md) | read | Retrieves timeline entries for a box in Streak. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Streak. |

