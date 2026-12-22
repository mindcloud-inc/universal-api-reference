# <img src="https://images.mindcloud.co/apps/icons/opn-form_1774467639959.png" alt="OpnForm logo" width="28" height="28"> OpnForm: Universal API

Create and manage forms, submissions, workspaces, and members

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/opnForm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opnform.com
- **Vendor API docs:** https://docs.opnform.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/opnForm/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Check Submission Export Status](actions/check-submission-export-status.md) | read | Retrieves submission export job status from OpnForm. |
| [Export Submissions CSV](actions/export-submissions-csv.md) | read | Exports form submissions as CSV from OpnForm. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from OpnForm. |
| [List Submissions](actions/list-submissions.md) | read | Lists submissions for an OpnForm form. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in OpnForm. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in OpnForm. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from OpnForm. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from OpnForm by slug. |
| [List Workspace Forms](actions/list-workspace-forms.md) | read | Lists forms in an OpnForm workspace. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in OpnForm. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Integration](actions/create-webhook-integration.md) | create | Creates a webhook integration in OpnForm. |
| [Delete Webhook Integration](actions/delete-webhook-integration.md) | delete | Deletes an existing webhook integration from OpnForm. |
| [List Form Integrations](actions/list-form-integrations.md) | read | Lists integrations for an OpnForm form. |
| [Update Webhook Integration](actions/update-webhook-integration.md) | update | Updates an existing webhook integration in OpnForm. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Workspace Invite](actions/cancel-workspace-invite.md) | delete | Cancels an invite in an OpnForm workspace. |
| [List Workspace Invites](actions/list-workspace-invites.md) | read | Lists invites in an OpnForm workspace. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workspace User](actions/add-workspace-user.md) | create | Adds a user to an OpnForm workspace. |
| [List Workspace Users](actions/list-workspace-users.md) | read | Lists users in an OpnForm workspace. |
| [Remove Workspace User](actions/remove-workspace-user.md) | delete | Removes a user from an OpnForm workspace. |
| [Update Workspace User Role](actions/update-workspace-user-role.md) | update | Updates a user's role in an OpnForm workspace. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in OpnForm. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from OpnForm. |
| [List Workspaces](actions/list-workspaces.md) | read | Lists all workspaces in the OpnForm account. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in OpnForm. |

