# <img src="https://images.mindcloud.co/apps/icons/damstra-forms_1776788361027.png" alt="Damstra Forms logo" width="28" height="28"> Damstra Forms: Universal API

Damstra Forms provides API access to digital form, project, template, user, drawing, punch list, and workflow records for connected Damstra Forms workspaces.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/damstraForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://damstratechnology.com/products/digital-forms
- **Vendor API docs:** https://sammapi.docs.apiary.io/#

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Action](actions/create-draft-action.md) | create | Creates a draft action in Damstra Forms. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from Damstra Forms. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from Damstra Forms. |
| [Update Action](actions/update-action.md) | update | Updates an action in Damstra Forms. |

### Approver Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Approver Type](actions/get-approver-type.md) | read | Retrieves an approver type from Damstra Forms. |
| [List Approver Types](actions/list-approver-types.md) | read | Retrieves approver types from Damstra Forms. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Damstra Forms. |

### Drawing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drawing](actions/get-drawing.md) | read | Retrieves a drawing from Damstra Forms. |
| [List Drawings](actions/list-drawings.md) | read | Retrieves drawings from Damstra Forms. |

### Drawing Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [List Drawing Annotations](actions/list-drawing-annotations.md) | read | Retrieves drawing annotations from Damstra Forms. |

### Drawing View

| Action | Operation | Description |
| --- | --- | --- |
| [List Drawing Views](actions/list-drawing-views.md) | read | Retrieves drawing views from Damstra Forms. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Close Form](actions/close-form.md) | update | Closes a form in Damstra Forms. |
| [Create Draft Form](actions/create-draft-form.md) | create | Creates a draft form in Damstra Forms. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Damstra Forms. |
| [Get Form Integration Representation](actions/get-form-integration-representation.md) | read | Retrieves a form in integration format from Damstra Forms. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Damstra Forms. |
| [Update Form](actions/update-form.md) | update | Updates a form in Damstra Forms. |

### Memo

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Memo](actions/create-draft-memo.md) | create | Creates a draft memo in Damstra Forms. |
| [Get Memo](actions/get-memo.md) | read | Retrieves a memo from Damstra Forms. |
| [List Memos](actions/list-memos.md) | read | Retrieves memos from Damstra Forms. |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation](actions/get-organisation.md) | read | Retrieves the organisation from Damstra Forms. |

### Organisation List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation List](actions/get-organisation-list.md) | read | Retrieves an organisation list from Damstra Forms. |
| [List Organisation Lists](actions/list-organisation-lists.md) | read | Retrieves organisation lists from Damstra Forms. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Damstra Forms. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Damstra Forms. |

### Project List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project List](actions/get-project-list.md) | read | Retrieves a project list from Damstra Forms. |
| [List Project Lists](actions/list-project-lists.md) | read | Retrieves project lists from Damstra Forms. |

### Project List Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project List Type](actions/get-project-list-type.md) | read | Retrieves a project list type from Damstra Forms. |
| [List Project List Types](actions/list-project-list-types.md) | read | Retrieves project list types from Damstra Forms. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Member](actions/get-project-member.md) | read | Retrieves a project member from Damstra Forms. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Damstra Forms. |

### Punch List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Punch List](actions/get-punch-list.md) | read | Retrieves a punch list from Damstra Forms. |
| [List Punch Lists](actions/list-punch-lists.md) | read | Retrieves punch lists from Damstra Forms. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submission Status](actions/get-submission-status.md) | read | Retrieves the status of a submitted request from Damstra Forms. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Damstra Forms. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Damstra Forms. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Damstra Forms. |
| [List Users](actions/list-users.md) | read | Retrieves users from Damstra Forms. |

### Wbs Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get WBS Item](actions/get-wbs-item.md) | read | Retrieves a WBS item from Damstra Forms. |
| [List WBS Items](actions/list-wbs-items.md) | read | Retrieves project WBS items from Damstra Forms. |

