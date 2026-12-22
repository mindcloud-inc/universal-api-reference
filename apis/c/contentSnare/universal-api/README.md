# <img src="https://images.mindcloud.co/apps/icons/content-snare_1773839959667.png" alt="Content Snare logo" width="28" height="28"> Content Snare: Universal API

Manage requests, clients, team members, templates, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contentSnare/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://contentsnare.com/
- **Vendor API docs:** https://api.contentsnare.com/partner_api/v1/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Requests](actions/list-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/list-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Content Snare. |
| [Delete Client](actions/delete-client.md) | delete | Deletes a client from Content Snare. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Content Snare. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Content Snare. |
| [Update Client](actions/update-client.md) | update | Updates a client in Content Snare. |

### Client Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Companies](actions/list-client-companies.md) | read | Retrieves client companies from Content Snare. |

### Communication Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Communications Schedules](actions/list-communications-schedules.md) | read | Retrieves communications schedules from Content Snare. |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current User Data](actions/retrieve-current-user-data.md) | read | Retrieves current user data from Content Snare. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Content Snare. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Approve All Submitted Page Fields](actions/approve-all-submitted-page-fields.md) | update | Approves all submitted fields for a page in Content Snare. |
| [Create Page](actions/create-page.md) | create | Creates a page in Content Snare. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Content Snare. |
| [Submit All Page Fields For Review](actions/submit-all-page-fields-for-review.md) | update | Submits all page fields for review in Content Snare. |

### Page Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Page Templates](actions/list-page-templates.md) | read | Retrieves page templates from Content Snare. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Approve All Submitted Fields](actions/approve-all-submitted-fields.md) | update | Approves all submitted fields for a request in Content Snare. |
| [Create Request](actions/create-request.md) | create | Creates a request in Content Snare. |
| [Delete Request](actions/delete-request.md) | delete | Deletes a request from Content Snare. |
| [Get Request](actions/get-request.md) | read | Retrieves a request from Content Snare. |
| [List Requests](actions/list-requests.md) | read | Retrieves requests from Content Snare. |
| [Review Request](actions/review-request.md) | update | Reviews a request field in Content Snare. |
| [Run Integration Actions](actions/run-integration-actions.md) | update | Runs integration actions for a request in Content Snare. |
| [Submit All Fields For Review](actions/submit-all-fields-for-review.md) | update | Submits all request fields for review in Content Snare. |
| [Update Request](actions/update-request.md) | update | Updates a request in Content Snare. |

### Request Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Request Templates](actions/list-request-templates.md) | read | Retrieves request templates from Content Snare. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Approve All Submitted Section Fields](actions/approve-all-submitted-section-fields.md) | update | Approves all submitted fields for a section in Content Snare. |
| [Create Section](actions/create-section.md) | create | Creates a section in Content Snare. |
| [Submit All Section Fields For Review](actions/submit-all-section-fields-for-review.md) | update | Submits all section fields for review in Content Snare. |

### Section Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Section Templates](actions/list-section-templates.md) | read | Retrieves section templates from Content Snare. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Member](actions/create-team-member.md) | create | Creates a team member in Content Snare. |
| [Delete Team Member](actions/delete-team-member.md) | delete | Deletes a team member from Content Snare. |
| [Get Team Member](actions/get-team-member.md) | read | Retrieves a team member from Content Snare. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Content Snare. |
| [Update Team Member](actions/update-team-member.md) | update | Updates a team member in Content Snare. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Content Snare. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Content Snare. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Content Snare. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Content Snare. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Content Snare. |

