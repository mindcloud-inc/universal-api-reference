# <img src="https://images.mindcloud.co/apps/icons/byteformslogo_1775656816537.png" alt="ByteForms logo" width="28" height="28"> ByteForms: Universal API

Create forms, collect responses, manage workspaces, and analyze submissions in ByteForms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/byteForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://forms.bytesuite.io
- **Vendor API docs:** https://forms.bytesuite.io/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteForms/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Response](actions/delete-response.md) | delete |  |
| [Export Responses CSV](actions/export-responses-csv.md) | read |  |
| [Export Responses XLSX](actions/export-responses-xlsx.md) | read |  |
| [Get Form Responses](actions/get-form-responses.md) | read | Retrieves responses for a ByteForms form by form ID. |
| [Get Response](actions/get-response.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form](actions/delete-form.md) | delete |  |
| [Get Form](actions/get-form.md) | read | Retrieves a form from ByteForms by form ID. |
| [Get Form Analytics](actions/get-form-analytics.md) | read |  |
| [Get Public Form](actions/get-public-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read | Retrieves forms created by the current ByteForms user. |
| [Update Form](actions/update-form.md) | update |  |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invited Members](actions/get-invited-members.md) | read |  |
| [List Workspace Invites](actions/list-workspace-invites.md) | read |  |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Members](actions/get-workspace-members.md) | read |  |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Limits](actions/get-subscription-limits.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Subscription](actions/get-active-subscription.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Update Current User](actions/update-current-user.md) | update |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

