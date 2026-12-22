# <img src="https://images.mindcloud.co/apps/icons/images-36_1775044587815.png" alt="Qntrl logo" width="28" height="28"> Qntrl: Universal API

Qntrl: Manage cards, forms, blueprints, and workflow activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qntrl/latest
- **Category:** Productivity / Project Management
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/qntrl/
- **Vendor API docs:** https://core.qntrl.com/apidoc.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Details](actions/get-organization-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Activities](actions/list-card-activities.md) | read | Retrieves card activities from Qntrl. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment Details](actions/get-attachment-details.md) | read | Retrieves attachment details from Qntrl. |
| [List Card Attachments](actions/list-card-attachments.md) | read | Retrieves card attachments from Qntrl. |

### Blueprint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blueprint Details](actions/get-blueprint-details.md) | read | Retrieves blueprint details from Qntrl. |
| [List Active Blueprints](actions/list-active-blueprints.md) | read | Retrieves active blueprints from Qntrl. |
| [List Blueprints](actions/list-blueprints.md) | read | Retrieves blueprints from Qntrl. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Details](actions/get-card-details.md) | read | Retrieves card details from Qntrl. |
| [List Cards](actions/list-cards.md) | read | Retrieves a list of cards from Qntrl. |
| [List Deleted Cards](actions/list-deleted-cards.md) | read | Retrieves deleted cards from Qntrl. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Comment Details](actions/get-card-comment-details.md) | read | Retrieves card comment details from Qntrl. |
| [List Card Comments](actions/list-card-comments.md) | read | Retrieves card comments from Qntrl. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Field Details](actions/get-custom-field-details.md) | read | Retrieves custom field details from Qntrl. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Qntrl. |

### Custom View

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom View Details](actions/get-custom-view-details.md) | read | Retrieves custom view details from Qntrl. |
| [List Custom Views](actions/list-custom-views.md) | read | Retrieves custom views from Qntrl. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Details](actions/get-form-details.md) | read | Retrieves form details from Qntrl. |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of forms from Qntrl. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Qntrl. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization details from Qntrl. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile Details](actions/get-profile-details.md) | read | Retrieves profile details from Qntrl. |
| [List Profile Permissions](actions/list-profile-permissions.md) | read | Retrieves profile permissions from Qntrl. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Qntrl. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Details](actions/get-report-details.md) | read | Retrieves report details from Qntrl. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Qntrl. |

### Report Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Folder Details](actions/get-report-folder-details.md) | read | Retrieves report folder details from Qntrl. |
| [List Report Folders](actions/list-report-folders.md) | read | Retrieves report folders from Qntrl. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role Details](actions/get-role-details.md) | read | Retrieves role details from Qntrl. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Qntrl. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get Row Details](actions/get-row-details.md) | read | Retrieves row details from a Qntrl table. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from a Qntrl table. |

### Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stage Details](actions/get-stage-details.md) | read | Retrieves stage details from Qntrl. |
| [List Stages](actions/list-stages.md) | read | Retrieves a list of stages from Qntrl. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Details](actions/get-table-details.md) | read | Retrieves table details from Qntrl. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from Qntrl. |

### Transition

| Action | Operation | Description |
| --- | --- | --- |
| [List Next Card Transitions](actions/list-next-card-transitions.md) | read | Retrieves next card transitions from Qntrl. |

### Transition Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transition Rule](actions/get-transition-rule.md) | read | Retrieves a transition rule from Qntrl. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My User Details](actions/get-my-user-details.md) | read | Retrieves your user details from Qntrl. |
| [Get User Details](actions/get-user-details.md) | read | Retrieves user details from Qntrl. |
| [List User Dropdown Values](actions/list-user-dropdown-values.md) | read | Retrieves user dropdown values from Qntrl. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Qntrl. |

### User Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Activity](actions/get-user-activity.md) | read | Retrieves user activity from Qntrl. |

### User Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Users](actions/export-users.md) | read | Retrieves an exported user list from Qntrl. |

