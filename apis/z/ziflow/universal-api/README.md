# <img src="https://images.mindcloud.co/apps/icons/ziflow_1775243547404.png" alt="Ziflow logo" width="28" height="28"> Ziflow: Universal API

Ziflow is an online proofing platform. This app provides access to the Ziflow REST API for working with proofs, folders, users/contacts, integrations, and related resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ziflow/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ziflow.com/
- **Vendor API docs:** https://api-docs.ziflow.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Comment Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment Label](actions/get-comment-label.md) | read | Retrieves a comment label from Ziflow by ID. |
| [List Comment Labels](actions/list-comment-labels.md) | read | Retrieves comment labels from your Ziflow account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Ziflow by ID or email. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Ziflow account. |

### Decision Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [List Decision Checklist](actions/list-decision-checklist.md) | read | Retrieves decision checklist settings from Ziflow. |

### Decision Checklist Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Decision Checklist Option](actions/get-decision-checklist-option.md) | read | Retrieves a decision checklist option from Ziflow. |

### Decision Reason

| Action | Operation | Description |
| --- | --- | --- |
| [List Decision Reasons](actions/list-decision-reasons.md) | read | Retrieves decision reasons settings from Ziflow. |

### Decision Reason Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Decision Reason Option](actions/get-decision-reason-option.md) | read | Retrieves a decision reason option from Ziflow. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Folder URL](actions/generate-folder-url.md) | read | Retrieves a folder URL from Ziflow. |
| [Get Folder](actions/get-folder.md) | read | Retrieves subfolders in a Ziflow folder. |
| [List Root Folders](actions/list-root-folders.md) | read | Retrieves root folders from your Ziflow account. |

### Intake Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Intake Forms](actions/list-intake-forms.md) | read | Retrieves intake forms from your Ziflow account. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from your Ziflow account. |

### Integration Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Integration Connections](actions/list-integration-connections.md) | read | Retrieves integration connections for a Ziflow app. |

### Integration Property Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Integration Property Groups](actions/list-integration-property-groups.md) | read | Retrieves integration property groups from Ziflow. |

### Integration Property Group Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Integration Property Group Properties](actions/list-integration-property-group-properties.md) | read | Retrieves integration property group properties from Ziflow. |

### Proof

| Action | Operation | Description |
| --- | --- | --- |
| [Get Proof](actions/get-proof.md) | read | Retrieves a proof from Ziflow by ID. |
| [Get Proof Reviewer URL](actions/get-proof-reviewer-url.md) | read | Retrieves a reviewer's proof URL from Ziflow. |
| [List Proofs](actions/list-proofs.md) | read | Retrieves proofs from your Ziflow account. |

### Proof Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Proof Activities](actions/list-proof-activities.md) | read | Retrieves proof activities from Ziflow by proof ID. |

### Proof Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Proof Comment](actions/get-proof-comment.md) | read | Retrieves a proof comment from Ziflow by ID. |
| [List Proof Comments](actions/list-proof-comments.md) | read | Retrieves proof comments from Ziflow by proof ID. |

### Proof Custom Property Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Proof Custom Property Groups](actions/list-proof-custom-property-groups.md) | read | Retrieves proof custom property groups from Ziflow. |

### Proof Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Proof Emails](actions/list-proof-emails.md) | read | Retrieves proof emails from Ziflow by proof ID. |

### Proof Summary Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Export Proof Summary PDF](actions/export-proof-summary-pdf.md) | read | Exports a proof summary to PDF from Ziflow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Ziflow by ID or email. |
| [List Users](actions/list-users.md) | read | Retrieves users from your Ziflow account. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions from your Ziflow account. |

### Workflow Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Template](actions/get-workflow-template.md) | read | Retrieves a workflow template from Ziflow by ID. |
| [List Workflow Templates](actions/list-workflow-templates.md) | read | Retrieves workflow templates from your Ziflow account. |

