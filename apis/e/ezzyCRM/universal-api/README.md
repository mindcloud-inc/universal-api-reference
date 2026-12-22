# <img src="https://images.mindcloud.co/apps/icons/ezzy-crm_1774977488849.png" alt="EzzyCRM logo" width="28" height="28"> EzzyCRM: Universal API

Manage leads, pipelines, stages, and CRM users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ezzyCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ezzycrm.com
- **Vendor API docs:** https://ezzycrm.com/api/GetApiDocument.aspx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ezzyCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Lead Assignee](actions/update-lead-assignee.md) | update |  |
| [Update Lead Stage](actions/update-lead-stage.md) | update |  |
| [Update Lead Status](actions/update-lead-status.md) | update |  |

### Lost Reason

| Action | Operation | Description |
| --- | --- | --- |
| [List Lost Reasons](actions/list-lost-reasons.md) | read |  |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read |  |

### Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Stages](actions/list-stages.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

