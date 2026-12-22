# <img src="https://images.mindcloud.co/apps/icons/dataway_1776449922594.png" alt="Dataway logo" width="28" height="28"> Dataway: Universal API

Dataway vendor API for service discovery, balance checks, biller validation, vending, and transaction lookup using vendor keys.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataway/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://datawayapp.com
- **Vendor API docs:** https://documenter.getpostman.com/view/421216/UV5Ukz4U

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataway/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Categories](actions/list-service-categories.md) | read | Retrieves available service categories from Dataway. |

### Ledger Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves the current vendor balance from Dataway. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Variations](actions/list-service-variations.md) | read | Retrieves service variations from Dataway for a selected service. |
| [List Services](actions/list-services.md) | read | Retrieves available services from Dataway for a selected category. |

### Service Request

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Biller](actions/validate-biller.md) | read | Validates a biller in Dataway for a selected service. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Query Transaction](actions/query-transaction.md) | read | Retrieves transaction details from Dataway by client reference. |
| [Vend Service](actions/vend-service.md) | create | Creates a new vend transaction in Dataway. |

