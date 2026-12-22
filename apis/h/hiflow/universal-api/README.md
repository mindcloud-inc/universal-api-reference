# <img src="https://images.mindcloud.co/apps/icons/hiflow_1776079445577.png" alt="Hiflow logo" width="28" height="28"> Hiflow: Universal API

Manage customers, projects, tasks, timesheets, estimates, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hiflow/latest
- **Category:** Productivity / Project Management
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hiflow.net
- **Vendor API docs:** https://www.hiflow.net/openapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiflow/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Hiflow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Hiflow. |

