# <img src="https://images.mindcloud.co/apps/icons/incontrol-logo-png-seeklogo-71149_1775841033344.png" alt="Incontrol logo" width="28" height="28"> Incontrol: Universal API

Incontrol is a quality and compliance platform for managing organizations, users, forms, drafts, documents, tasks, notifications, and cases.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/incontrol/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://incontrol.app
- **Vendor API docs:** https://portal.incontrol.app/swagger/index.html?urls.primaryName=Public%20API%20(v1)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Token](actions/verify-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/verify-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Case Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case Note](actions/get-case-note.md) | read | Retrieves details for a case note from Incontrol. |
| [List Case Notes](actions/list-case-notes.md) | read | Retrieves a list of case notes from Incontrol. |

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Case](actions/get-case.md) | read | Retrieves details for a case from Incontrol. |
| [List Cases](actions/list-cases.md) | read | Retrieves a list of cases from Incontrol. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Download Document](actions/download-document.md) | read | Downloads a document from Incontrol in the requested file type. |
| [Get Document](actions/get-document.md) | read | Retrieves details for a document from Incontrol. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from Incontrol. |

### Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Get Draft](actions/get-draft.md) | read | Retrieves details for a draft from Incontrol. |
| [List Drafts](actions/list-drafts.md) | read | Retrieves a list of drafts from Incontrol. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from Incontrol. |
| [Get File](actions/get-file.md) | read | Retrieves details for a file from Incontrol. |

### Form Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Templates](actions/list-form-templates.md) | read | Retrieves a list of form templates from Incontrol. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves details for a form from Incontrol. |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of forms from Incontrol. |

### Local Data Connector

| Action | Operation | Description |
| --- | --- | --- |
| [List Local Data Connectors](actions/list-local-data-connectors.md) | read | Retrieves a list of local data connectors from Incontrol. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read | Retrieves details for a notification from Incontrol. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves a list of notifications from Incontrol. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves details for an organization from Incontrol. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Incontrol. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves details for a task from Incontrol. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Incontrol. |

### Test Token

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Token](actions/verify-api-token.md) | read | Verifies an Incontrol API token and returns its scope. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves details for a user from Incontrol. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Incontrol. |

