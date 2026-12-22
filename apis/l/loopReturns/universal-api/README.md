# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1755106158710.png" alt="Loop Returns logo" width="28" height="28"> Loop Returns: Universal API

Loop Returns through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loopReturns/latest
- **Category:** Commerce
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loopreturns.com
- **Vendor API docs:** https://docs.loopreturns.com/api-reference/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Returns](actions/list-returns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/list-returns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Flag Return

| Action | Operation | Description |
| --- | --- | --- |
| [Flag Return](actions/flag-return.md) | create | Flag a return in Loop for review. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Destinations](actions/list-destinations.md) | read | Retrieve all destinations. |

### Process Return

| Action | Operation | Description |
| --- | --- | --- |
| [Process Return](actions/process-return.md) | update | Process a return in Loop based on the return ID. Processing a return will archive it in Loop and fulfill any remaining outcomes, such as… |

### Return Items

| Action | Operation | Description |
| --- | --- | --- |
| [Grade Items](actions/grade-items.md) | update | Grade the condition of return line items. |

### Returns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Return Details](actions/list-return-details.md) | read | Get the details of a specific return based on a return’s ID, an order name, or a Shopify order ID. |
| [List Returns](actions/list-returns.md) | read | Pull a detailed list of returns created within a given timeframe. |

### Shipment Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Happy Returns Shipment Items](actions/get-happy-returns-shipment-items.md) | read |  |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Happy Returns Shipments](actions/get-happy-returns-shipments.md) | read |  |

