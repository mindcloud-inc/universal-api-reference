# <img src="https://images.mindcloud.co/apps/icons/hotspot-system_1774373079261.png" alt="HotspotSystem logo" width="28" height="28"> HotspotSystem: Universal API

Cloud-based hotspot management platform for guest Wi-Fi operations, locations, vouchers, subscribers, and access transaction reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hotspotSystem/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hotspotsystem.com/
- **Vendor API docs:** https://www.hotspotsystem.com/apidocs/api/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Credentials](actions/verify-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves the resource owner's customers from HotspotSystem. |
| [List Customers by Location](actions/list-customers-by-location.md) | read | Retrieves customers at a specific location from HotspotSystem. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves the resource owner's locations from HotspotSystem. |

### Location Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Location Options](actions/list-location-options.md) | read | Retrieves the resource owner's locations as options from HotspotSystem. |

### Mac Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List MAC Transactions](actions/list-mac-transactions.md) | read | Retrieves the resource owner's MAC transactions from HotspotSystem. |
| [List MAC Transactions by Location](actions/list-mac-transactions-by-location.md) | read | Retrieves MAC transactions at a specific location from HotspotSystem. |

### Owner

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Credentials](actions/verify-credentials.md) | read | Verifies HotspotSystem credentials and retrieves owner details. |

### Paid Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Paid Transactions](actions/list-paid-transactions.md) | read | Retrieves the resource owner's paid transactions from HotspotSystem. |

### Social Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Social Transactions](actions/list-social-transactions.md) | read | Retrieves the resource owner's social transactions from HotspotSystem. |
| [List Social Transactions by Location](actions/list-social-transactions-by-location.md) | read | Retrieves social transactions at a specific location from HotspotSystem. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves the resource owner's subscribers from HotspotSystem. |
| [List Subscribers by Location](actions/list-subscribers-by-location.md) | read | Retrieves subscribers at a specific location from HotspotSystem. |

### Voucher Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Voucher Transactions](actions/list-voucher-transactions.md) | read | Retrieves the resource owner's voucher transactions from HotspotSystem. |
| [List Voucher Transactions by Location](actions/list-voucher-transactions-by-location.md) | read | Retrieves voucher transactions at a specific location from HotspotSystem. |

