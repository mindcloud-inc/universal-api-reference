# <img src="https://images.mindcloud.co/apps/icons/superglue_1775853591440.png" alt="Superglue logo" width="28" height="28"> Superglue: Universal API

Run tools, inspect runs, and manage end-user access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superglue/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://superglue.cloud
- **Vendor API docs:** https://docs.superglue.cloud/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tools](actions/list-tools.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superglue/actions/list-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (14)

### Enduser

| Action | Operation | Description |
| --- | --- | --- |
| [Create End User](actions/create-end-user.md) | create |  |
| [Delete End User](actions/delete-end-user.md) | delete |  |
| [Get End User Details](actions/get-end-user-details.md) | read |  |
| [List End Users](actions/list-end-users.md) | read |  |
| [Update End User](actions/update-end-user.md) | update |  |

### Portalinvitation

| Action | Operation | Description |
| --- | --- | --- |
| [Send Portal Invitation Email](actions/send-portal-invitation-email.md) | create |  |

### Portallink

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Portal Link](actions/generate-portal-link.md) | create |  |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Run](actions/cancel-run.md) | update | Cancels an existing run in Superglue. |
| [Get Run Status and Metadata](actions/get-run-status-and-metadata.md) | read | Retrieves run status and metadata from Superglue. |
| [List Runs](actions/list-runs.md) | read | Retrieves runs from Superglue. |
| [Run Tool](actions/run-tool.md) | create | Runs a tool in Superglue. |

### Runresult

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Run Results](actions/get-full-run-results.md) | read | Retrieves full run results from Superglue. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tool Details](actions/get-tool-details.md) | read | Retrieves tool details from Superglue. |
| [List Tools](actions/list-tools.md) | read | Retrieves tools from Superglue. |

