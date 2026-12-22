# <img src="https://images.mindcloud.co/apps/icons/clip-path-group-5_1781898776824.png" alt="HrFlow.ai logo" width="28" height="28"> HrFlow.ai: Universal API

Search, parse, enrich, and manage candidate and job data with HrFlow.ai's recruiting API platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hrFlowai/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hrflow.ai/
- **Vendor API docs:** https://developers.hrflow.ai/docs/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Credentials](actions/validate-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hrFlowai/actions/validate-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read | Retrieves boards for the authenticated HrFlow.ai team. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources for the authenticated HrFlow.ai team. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Credentials](actions/validate-credentials.md) | read | Verifies HrFlow.ai API credentials and retrieves team details. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows for the authenticated HrFlow.ai team. |

