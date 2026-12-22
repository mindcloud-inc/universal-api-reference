# <img src="https://images.mindcloud.co/apps/icons/close_1772651689350.png" alt="Close logo" width="28" height="28"> Close: Universal API

Manage leads, communicate across channels, automate follow-ups, and close deals.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/close/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://close.com
- **Vendor API docs:** https://developer.close.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/close/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Close. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Close. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Close. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Close. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Close. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Close. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template from Close. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from Close. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Close. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Close. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Close. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Close. |
| [Merge Leads](actions/merge-leads.md) | create | Merges two leads in Close. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Close. |

### Lead Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Statuses](actions/list-lead-statuses.md) | read | Retrieves lead statuses from Close. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in Close. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an existing opportunity from Close. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from Close. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from Close. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in Close. |

### Opportunity Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Statuses](actions/list-opportunity-statuses.md) | read | Retrieves opportunity statuses from Close. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Close. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [List Sequences](actions/list-sequences.md) | read | Retrieves workflow sequences from Close. |

### Smart View

| Action | Operation | Description |
| --- | --- | --- |
| [Create Smart View](actions/create-smart-view.md) | create | Creates a new smart view in Close. |
| [Delete Smart View](actions/delete-smart-view.md) | delete | Deletes an existing smart view from Close. |
| [Get Smart View](actions/get-smart-view.md) | read | Retrieves a smart view from Close. |
| [List Smart Views](actions/list-smart-views.md) | read | Retrieves smart views from Close. |
| [Update Smart View](actions/update-smart-view.md) | update | Updates an existing smart view in Close. |

### Sms Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Template](actions/get-sms-template.md) | read | Retrieves an SMS template from Close. |
| [List SMS Templates](actions/list-sms-templates.md) | read | Retrieves SMS templates from Close. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Close. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Close. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Close. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Close. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Close. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves your current user profile from Close. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Close. |
| [List Users](actions/list-users.md) | read | Retrieves users from Close. |

### User Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List User Availabilities](actions/list-user-availabilities.md) | read | Retrieves user availability statuses from Close. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook subscription from Close. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions from Close. |

