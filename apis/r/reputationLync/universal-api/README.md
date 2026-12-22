# <img src="https://images.mindcloud.co/apps/icons/tmp5fs-qnwr_1774459675879.png" alt="ReputationLync logo" width="28" height="28"> ReputationLync: Universal API

Manage customers and automate review requests and feedback outreach

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reputationLync/latest
- **Category:** Support / Customer Success
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reputationlyncs.com
- **Vendor API docs:** https://documenter.getpostman.com/view/25361963/2s93Xzw2bS

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reputationLync/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read | Validates an API key in ReputationLync. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer](actions/add-customer.md) | create | Creates a new customer in ReputationLync. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from ReputationLync. |

