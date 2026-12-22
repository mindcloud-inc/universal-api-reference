# <img src="https://images.mindcloud.co/apps/icons/log-me-in_1776113843258.png" alt="LogMeIn logo" width="28" height="28"> LogMeIn: Universal API

LogMeIn Resolve wrapper for sessions, alerts, ticketing, devices, reporting, and knowledge base workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logMeIn/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.logmein.com/products/resolve
- **Vendor API docs:** https://developer.goto.com/LogMeInResolve/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Settings](actions/get-user-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/get-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Alerts](actions/acknowledge-alerts.md) | update | Updates alerts by acknowledging them in LogMeIn. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves a filtered list of alerts from LogMeIn. |

### Alert Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Alert Subscriptions](actions/list-alert-subscriptions.md) | read | Retrieves alert webhook subscriptions from LogMeIn. |
| [Upsert Alert Webhook Subscription](actions/upsert-alert-webhook-subscription.md) | update | Creates or updates an alert webhook subscription in LogMeIn. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Devices GraphQL Query](actions/execute-devices-graphql-query.md) | read | Executes a devices GraphQL query in LogMeIn. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in LogMeIn. |
| [Get Incident](actions/get-incident.md) | read | Retrieves an existing incident from LogMeIn. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves a list of incidents from LogMeIn. |
| [Update Incident](actions/update-incident.md) | update | Updates an existing incident in LogMeIn. |

### Incident Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Incident Comment](actions/add-incident-comment.md) | create | Creates a new incident comment in LogMeIn. |
| [Update Incident Comment](actions/update-incident-comment.md) | update | Updates an existing incident comment in LogMeIn. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Settings](actions/get-user-settings.md) | read | Retrieves knowledge base user settings from LogMeIn. |

### Knowledge Base Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new knowledge base document in LogMeIn. |
| [Download Document](actions/download-document.md) | read | Downloads a knowledge base document from LogMeIn. |
| [Find Related Documents](actions/find-related-documents.md) | read | Finds related knowledge base documents in LogMeIn. |
| [Find Related Documents By Text](actions/find-related-documents-by-text.md) | read | Finds related knowledge base documents in LogMeIn by text. |
| [Get Document](actions/get-document.md) | read | Retrieves a knowledge base document from LogMeIn. |
| [List Documents](actions/list-documents.md) | read | Retrieves knowledge base documents from LogMeIn. |
| [Move Document](actions/move-document.md) | update | Moves an existing knowledge base document in LogMeIn. |
| [Update Document](actions/update-document.md) | update | Updates an existing knowledge base document in LogMeIn. |

### Knowledge Base Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Document](actions/create-draft-document.md) | create | Creates a new draft document in LogMeIn. |
| [Download Draft Document](actions/download-draft-document.md) | read | Downloads a draft document from LogMeIn. |
| [Get Draft Document](actions/get-draft-document.md) | read | Retrieves a draft document from LogMeIn. |
| [Get Latest Document Draft](actions/get-latest-document-draft.md) | read | Retrieves the latest document draft from LogMeIn. |
| [List Draft Documents](actions/list-draft-documents.md) | read | Retrieves draft knowledge base documents from LogMeIn. |
| [Publish Draft Document](actions/publish-draft-document.md) | update | Publishes a draft document in LogMeIn. |
| [Update Draft Document](actions/update-draft-document.md) | update | Updates an existing draft document in LogMeIn. |

### Knowledge Base Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new knowledge base folder in LogMeIn. |
| [List Folders](actions/list-folders.md) | read | Retrieves knowledge base folders from LogMeIn. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing knowledge base folder in LogMeIn. |

### Reporting

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Reporting GraphQL Query](actions/execute-reporting-graphql-query.md) | create | Executes a reporting GraphQL query in LogMeIn. |

### Support Session

| Action | Operation | Description |
| --- | --- | --- |
| [Close Session](actions/close-session.md) | update | Closes an existing support session in LogMeIn. |
| [Create Support Session](actions/create-support-session.md) | create | Creates a new support session in LogMeIn. |
| [Get Session Mailto Link](actions/get-session-mailto-link.md) | read | Retrieves a session email invitation link from LogMeIn. |
| [Get Session State](actions/get-session-state.md) | read | Retrieves a support session state from LogMeIn. |
| [Send Session SMS Invitation](actions/send-session-sms-invitation.md) | create | Sends a session SMS invitation from LogMeIn. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [List Tenants](actions/list-tenants.md) | read | Retrieves a list of tenants from LogMeIn. |

### Ticketing Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticketing Service](actions/get-ticketing-service.md) | read | Retrieves a ticketing service from LogMeIn. |
| [Get Ticketing Services](actions/get-ticketing-services.md) | read | Retrieves available ticketing services from LogMeIn. |

### Ticketing User

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticketing Users](actions/list-ticketing-users.md) | read | Retrieves available ticketing users from LogMeIn. |

