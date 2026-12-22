# <img src="https://images.mindcloud.co/apps/icons/feathery_1774012170112.png" alt="Feathery logo" width="28" height="28"> Feathery: Universal API

Build forms, collect submissions, and generate documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/feathery/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.feathery.io
- **Vendor API docs:** https://api-docs.feathery.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account Information](actions/retrieve-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Account](actions/edit-account.md) | update |  |
| [Invite Accounts](actions/invite-accounts.md) | create |  |
| [Remove Account](actions/remove-account.md) | delete |  |
| [Retrieve Account Information](actions/retrieve-account-information.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Fill or Sign a Document Template](actions/fill-or-sign-a-document-template.md) | create |  |
| [List Document Templates](actions/list-document-templates.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Emails Sent From Form](actions/list-emails-sent-from-form.md) | read |  |

### Email Issue

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Issues](actions/list-email-issues.md) | read |  |

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document Envelope](actions/delete-document-envelope.md) | delete |  |
| [List Document Envelopes](actions/list-document-envelopes.md) | read |  |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List All Data for a User](actions/list-all-data-for-a-user.md) | read |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Copy a Form](actions/copy-a-form.md) | create |  |
| [Create a Form](actions/create-a-form.md) | create |  |
| [Delete a Form](actions/delete-a-form.md) | delete |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Retrieve Form Schema](actions/retrieve-form-schema.md) | read |  |
| [Update a Form](actions/update-a-form.md) | update |  |

### Hidden Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hidden Field](actions/create-hidden-field.md) | create |  |
| [List Hidden Fields](actions/list-hidden-fields.md) | read |  |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [List API Connector Errors](actions/list-api-connector-errors.md) | read |  |
| [List Quik Integration Requests](actions/list-quik-integration-requests.md) | read |  |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Form Submissions](actions/create-or-update-form-submissions.md) | create |  |
| [Export Form Submission PDF](actions/export-form-submission-pdf.md) | create |  |
| [List Form Submissions](actions/list-form-submissions.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create and Fetch a User](actions/create-and-fetch-a-user.md) | create |  |
| [Delete a User](actions/delete-a-user.md) | delete |  |
| [Get User Form Session](actions/get-user-form-session.md) | read |  |
| [List All Users](actions/list-all-users.md) | read |  |

