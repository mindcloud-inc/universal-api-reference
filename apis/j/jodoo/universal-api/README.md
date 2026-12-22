# <img src="https://images.mindcloud.co/apps/icons/jodoo_1774459799577.png" alt="Jodoo logo" width="28" height="28"> Jodoo: Universal API

Manage Jodoo apps, forms, records, workflows, and contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jodoo/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jodoo.com
- **Vendor API docs:** https://help.jodoo.com/en/collections/11230973-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Approval Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Approval Comments](actions/get-approval-comments.md) | read |  |

### Apps

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read |  |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read |  |

### Members

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create |  |
| [Get Member](actions/get-member.md) | read |  |
| [List Department Members](actions/list-department-members.md) | read |  |
| [Update Member](actions/update-member.md) | update |  |

### Records

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create |  |
| [Create Records](actions/create-records.md) | create |  |
| [Delete Record](actions/delete-record.md) | delete |  |
| [Delete Records](actions/delete-records.md) | delete |  |
| [Get Record](actions/get-record.md) | read |  |
| [List Records](actions/list-records.md) | read |  |
| [Update Record](actions/update-record.md) | update |  |
| [Update Records](actions/update-records.md) | update |  |

### Workflow Instances

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Instance](actions/get-workflow-instance.md) | read |  |

### Workflow Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Instance Logs](actions/get-workflow-instance-logs.md) | read |  |

### Workflow Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Tasks](actions/list-workflow-tasks.md) | read |  |
| [Reject Workflow Task](actions/reject-workflow-task.md) | update |  |
| [Return Workflow Task](actions/return-workflow-task.md) | update |  |
| [Submit Workflow Task](actions/submit-workflow-task.md) | update |  |
| [Transfer Workflow Task](actions/transfer-workflow-task.md) | update |  |
| [Withdraw Workflow Task](actions/withdraw-workflow-task.md) | update |  |

