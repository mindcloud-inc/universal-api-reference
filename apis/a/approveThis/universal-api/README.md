# <img src="https://images.mindcloud.co/apps/icons/approve-this_1776891621245.png" alt="ApproveThis logo" width="28" height="28"> ApproveThis: Universal API

Manage approval templates, workflows, and approval decisions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/approveThis/latest
- **Category:** Productivity / Project Management
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.approvethis.com
- **Vendor API docs:** https://app.approvethis.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workflows](actions/list-workflows.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/list-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new approval template in ApproveThis. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an approval template from ApproveThis by slug. |
| [Generate Template](actions/generate-template.md) | create | Creates an approval template from JSON data in ApproveThis. |
| [Get Template](actions/get-template.md) | read | Retrieves an approval template from ApproveThis by slug. |
| [List Template Fields](actions/list-template-fields.md) | read | Retrieves fields for an approval template in ApproveThis. |
| [List Templates](actions/list-templates.md) | read | Retrieves approval templates from your ApproveThis workspace. |
| [Update Template](actions/update-template.md) | update | Updates an existing approval template in ApproveThis. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a workflow from an ApproveThis template. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from ApproveThis by ID. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves approval workflows from your ApproveThis workspace. |

