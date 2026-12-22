# <img src="https://images.mindcloud.co/apps/icons/favicon_1776441529529.png" alt="Chargeblast logo" width="28" height="28"> Chargeblast: Universal API

Chargeblast helps merchants prevent chargebacks through alerts, digital receipts, deflections, merchant enrollment, and related API-driven dispute-prevention workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargeblast/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chargeblast.com/
- **Vendor API docs:** https://docs.chargeblast.com/api-reference/getting-started/guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Alerts](actions/fetch-alerts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeblast/actions/fetch-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Alerts](actions/fetch-alerts.md) | read | Retrieves alerts from Chargeblast. |

### Deflection Log

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Deflection Logs](actions/fetch-deflection-logs.md) | read | Retrieves deflection logs from Chargeblast. |

### Descriptor

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Descriptors](actions/fetch-descriptors.md) | read | Retrieves descriptors from Chargeblast. |

### Ip Data

| Action | Operation | Description |
| --- | --- | --- |
| [Upload IP Data](actions/upload-ip-data.md) | create | Uploads IP data to Chargeblast. |

### Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Merchant](actions/fetch-merchant.md) | read | Retrieves a merchant from Chargeblast. |
| [Fetch Merchants](actions/fetch-merchants.md) | read | Retrieves merchants from Chargeblast. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Order](actions/fetch-order.md) | read | Retrieves an order from Chargeblast. |
| [Fetch Orders](actions/fetch-orders.md) | read | Retrieves orders from Chargeblast. |
| [Upload Orders](actions/upload-orders.md) | create | Uploads orders to Chargeblast. |

