# <img src="https://images.mindcloud.co/apps/icons/images-1_1773426684967.jpeg" alt="noCRM.io logo" width="28" height="28"> noCRM.io: Universal API

Connect noCRM.io to read and manage leads, comments, assignments, metadata, users, teams, and client folders through the noCRM REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/noCRMio/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nocrm.io
- **Vendor API docs:** https://www.nocrm.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Leads](actions/list-leads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Action History

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Action Histories](actions/list-lead-action-histories.md) | read | Retrieves lead action histories from noCRM.io. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from noCRM.io. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from noCRM.io. |

### Client Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Folder](actions/create-client-folder.md) | create | Creates a new client folder in noCRM.io. |
| [Delete Client Folder](actions/delete-client-folder.md) | delete | Deletes an existing client folder from noCRM.io. |
| [List Client Folders](actions/list-client-folders.md) | read | Retrieves client folders from noCRM.io. |
| [Retrieve Client Folder](actions/retrieve-client-folder.md) | read | Retrieves client folder details from noCRM.io. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Comment](actions/create-lead-comment.md) | create | Creates a new lead comment in noCRM.io. |
| [Delete Lead Comment](actions/delete-lead-comment.md) | delete | Deletes an existing lead comment from noCRM.io. |
| [List Lead Comments](actions/list-lead-comments.md) | read | Retrieves lead comments from noCRM.io. |
| [Update Lead Comment](actions/update-lead-comment.md) | update | Updates an existing lead comment in noCRM.io. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from noCRM.io. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead To Client Folder](actions/add-lead-to-client-folder.md) | update | Adds a lead to a client folder in noCRM.io. |
| [Assign Lead](actions/assign-lead.md) | update | Assigns a lead in noCRM.io. |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in noCRM.io. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from noCRM.io. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from noCRM.io. |
| [List Unassigned Leads](actions/list-unassigned-leads.md) | read | Retrieves unassigned leads from noCRM.io. |
| [Retrieve Lead](actions/retrieve-lead.md) | read | Retrieves lead details from noCRM.io. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in noCRM.io. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from noCRM.io. |

### Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Steps](actions/list-steps.md) | read | Retrieves steps from noCRM.io. |
| [Retrieve Step](actions/retrieve-step.md) | read | Retrieves step details from noCRM.io. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Predefined Tags](actions/list-predefined-tags.md) | read | Retrieves predefined tags from noCRM.io. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from noCRM.io. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves user details from noCRM.io. |

