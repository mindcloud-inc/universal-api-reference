# <img src="https://images.mindcloud.co/apps/icons/airslate_1776179277947.png" alt="Airslate logo" width="28" height="28"> Airslate: Universal API

Airslate is a document workflow automation platform for organizations to create, send, manage, and track document-driven workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airslate/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 84
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.airslate.com
- **Vendor API docs:** https://docs.airslate.io/docs/airslate-api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airslate/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (84)

### Bot Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Bot Logs](actions/list-workflow-bot-logs.md) | read | Retrieves workflow bot logs from airSlate. |

### Bots

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Template Bot](actions/attach-template-bot.md) | create | Attaches a bot to a template in airSlate. |
| [List Available Bots](actions/list-available-bots.md) | read | Retrieves available bot records from airSlate. |
| [List Template Bots](actions/list-template-bots.md) | read | Retrieves template bot records from airSlate. |
| [Remove Template Bot](actions/remove-template-bot.md) | delete | Removes a template bot from airSlate. |
| [Update Template Bot](actions/update-template-bot.md) | update | Updates a template bot in airSlate. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Add Web Form Field](actions/add-web-form-field.md) | create | Adds a field to a web form in airSlate. |
| [Delete Web Form Field](actions/delete-web-form-field.md) | delete | Deletes a web form field from airSlate. |
| [Get Web Form Field by ID](actions/get-web-form-field-by-id.md) | read | Retrieves a web form field by ID from airSlate. |
| [Update Web Form Field](actions/update-web-form-field.md) | update | Updates a web form field in airSlate. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template Document](actions/delete-template-document.md) | delete | Deletes a template document from airSlate. |
| [Download Workflow Documents](actions/download-workflow-documents.md) | read | Downloads workflow document files from airSlate. |
| [Generate Template DOCX Document](actions/generate-template-docx-document.md) | create | Creates a DOCX template document in airSlate. |
| [Get Template Document by ID](actions/get-template-document-by-id.md) | read | Retrieves a template document by ID from airSlate. |
| [Get Template Version Document by ID](actions/get-template-version-document-by-id.md) | read | Retrieves a template version document by ID from airSlate. |
| [Get Workflow Document by ID](actions/get-workflow-document-by-id.md) | read | Retrieves a workflow document by ID from airSlate. |
| [List Template Documents](actions/list-template-documents.md) | read | Retrieves template document records from airSlate. |
| [List Template Version Documents](actions/list-template-version-documents.md) | read | Retrieves template version documents from airSlate. |
| [List Workflow Documents](actions/list-workflow-documents.md) | read | Retrieves workflow document records from airSlate. |
| [Prefill Template Document](actions/prefill-template-document.md) | update | Prefills a template document in airSlate. |
| [Upload Template Document](actions/upload-template-document.md) | create | Uploads a template document to airSlate. |

### Field Assignments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Document Assignments](actions/get-template-document-assignments.md) | read | Retrieves template document assignments from airSlate. |
| [Get Template Version Document Assignments](actions/get-template-version-document-assignments.md) | read | Retrieves template version document assignments from airSlate. |
| [Set Template Document Assignments](actions/set-template-document-assignments.md) | create | Sets template document assignments in airSlate. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Placeholder Form](actions/create-document-placeholder-form.md) | create | Creates a document placeholder form in airSlate. |
| [Create Web Form](actions/create-web-form.md) | create | Creates a web form in airSlate. |
| [List Form Templates](actions/list-form-templates.md) | read | Retrieves form template records from airSlate. |
| [Update Document Placeholder Form](actions/update-document-placeholder-form.md) | update | Updates a document placeholder form in airSlate. |
| [Update Web Form](actions/update-web-form.md) | update | Updates a web form in airSlate. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Group](actions/create-organization-group.md) | create | Creates a new organization group in airSlate. |
| [Delete Organization Group](actions/delete-organization-group.md) | delete | Deletes an organization group from airSlate. |
| [List Organization Groups](actions/list-organization-groups.md) | read | Retrieves organization group records from airSlate. |
| [Rename Organization Group](actions/rename-organization-group.md) | update | Renames an organization group in airSlate. |

### Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Log by ID](actions/get-log-by-id.md) | read | Retrieves a log by ID from airSlate. |
| [List Logs](actions/list-logs.md) | read | Retrieves all log records from airSlate. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Members](actions/add-group-members.md) | create | Adds members to a group in airSlate. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves group member records from airSlate. |
| [Remove Group Member](actions/remove-group-member.md) | delete | Removes a group member from airSlate. |
| [Update Group Member Role](actions/update-group-member-role.md) | update | Updates a group member role in airSlate. |

### Organization Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Settings](actions/get-organization-settings.md) | read | Retrieves organization settings details from airSlate. |
| [Update Organization Settings](actions/update-organization-settings.md) | update | Updates existing organization settings in airSlate. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in airSlate. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves all organization records from airSlate. |

### Step Jumps

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Step Jump](actions/create-template-step-jump.md) | create | Creates a template step jump in airSlate. |
| [Delete Template Step Jump](actions/delete-template-step-jump.md) | delete | Deletes a template step jump from airSlate. |
| [List Template Step Jumps](actions/list-template-step-jumps.md) | read | Retrieves template step jumps from airSlate. |
| [Update Template Step Jump](actions/update-template-step-jump.md) | update | Updates a template step jump in airSlate. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Template Tag](actions/add-template-tag.md) | create | Adds a tag to a template in airSlate. |
| [List Template Tags](actions/list-template-tags.md) | read | Retrieves template tag records from airSlate. |
| [Remove Template Tag](actions/remove-template-tag.md) | delete | Removes a tag from a template in airSlate. |

### Template Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Link](actions/create-template-link.md) | create | Creates a template link in airSlate. |

### Template Steps

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Step](actions/create-template-step.md) | create | Creates a new template step in airSlate. |
| [Delete Template Step](actions/delete-template-step.md) | delete | Deletes a template step from airSlate. |
| [List Template Steps](actions/list-template-steps.md) | read | Retrieves template step records from airSlate. |
| [List Template Version Steps](actions/list-template-version-steps.md) | read | Retrieves template version steps from airSlate. |
| [Update Template Step](actions/update-template-step.md) | update | Updates a template step in airSlate. |

### Template Versions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Version](actions/create-template-version.md) | create | Creates a new template version in airSlate. |
| [List Template Versions](actions/list-template-versions.md) | read | Retrieves template version records from airSlate. |
| [Publish Template Version](actions/publish-template-version.md) | update | Publishes a template version in airSlate. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in airSlate. |
| [Create Template Copy](actions/create-template-copy.md) | create | Creates a copy of a template in airSlate. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from airSlate. |
| [Get Template by ID](actions/get-template-by-id.md) | read | Retrieves a template by ID from airSlate. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from an airSlate organization. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in airSlate. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Organization User Invite](actions/cancel-organization-user-invite.md) | delete | Cancels an organization user invite in airSlate. |
| [Get Organization User by ID](actions/get-organization-user-by-id.md) | read | Retrieves an organization user by ID from airSlate. |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user profile details from airSlate. |
| [Invite Organization User](actions/invite-organization-user.md) | create | Invites a user to an organization in airSlate. |
| [List Organization Users](actions/list-organization-users.md) | read | Retrieves organization user records from airSlate. |
| [Remove Organization User](actions/remove-organization-user.md) | delete | Removes an organization user from airSlate. |
| [Update Organization User](actions/update-organization-user.md) | update | Updates an organization user in airSlate. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in airSlate. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from airSlate. |
| [Get Webhook by ID](actions/get-webhook-by-id.md) | read | Retrieves a webhook by ID from airSlate. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhook records from airSlate. |

### Workflow Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Link](actions/create-workflow-link.md) | create | Creates a workflow link in airSlate. |
| [Get Workflow View Link](actions/get-workflow-view-link.md) | read | Retrieves a workflow view link from airSlate. |
| [List Workflow Anonymous Links](actions/list-workflow-anonymous-links.md) | read | Retrieves anonymous workflow links from airSlate. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in airSlate. |
| [Create Workflow Batch](actions/create-workflow-batch.md) | create | Creates a workflow batch in airSlate. |
| [Get Workflow by ID](actions/get-workflow-by-id.md) | read | Retrieves a workflow by ID from airSlate. |
| [Invite Workflow Recipients](actions/invite-workflow-recipients.md) | create | Invites recipients to a workflow in airSlate. |
| [List Template Workflows](actions/list-template-workflows.md) | read | Retrieves workflows for a template in airSlate. |

