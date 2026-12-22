# <img src="https://images.mindcloud.co/apps/icons/favicon-13_1775163530366.png" alt="OTO logo" width="28" height="28"> OTO: Universal API

Manage shipping accounts, orders, shipments, and tracking in OTO

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oTO/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tryoto.com/
- **Vendor API docs:** https://help.tryoto.com/en/support/solutions/folders/150000545667

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account information from the OTO API. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Cancels an existing order in OTO. |
| [Get Order Details](actions/get-order-details.md) | read | Retrieves order details from the OTO API. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from OTO. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Box](actions/add-box.md) | create | Creates a new box in OTO. |
| [Check Coverage](actions/check-coverage.md) | read | Checks delivery coverage in the OTO API. |
| [Check Delivery Fee](actions/check-delivery-fee.md) | read | Checks delivery fees in the OTO API. |
| [Check OTO Delivery Fee](actions/check-oto-delivery-fee.md) | read | Checks OTO delivery fees in the OTO API. |
| [Create Brand](actions/create-brand.md) | create | Creates a new brand in OTO. |
| [Get Boxes](actions/get-boxes.md) | read | Retrieves boxes from the OTO API. |
| [Get Client Info](actions/get-client-info.md) | read | Retrieves client information from the OTO API. |
| [List Available Cities](actions/list-available-cities.md) | read | Retrieves available cities from the OTO API. |
| [List Available Time Slots](actions/list-available-time-slots.md) | read | Retrieves available time slots from the OTO API. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from the OTO API. |
| [List Cities](actions/list-cities.md) | read | Retrieves cities from the OTO API. |
| [List Credit Transactions](actions/list-credit-transactions.md) | read | Retrieves credit transactions from the OTO API. |
| [List Delivery Companies](actions/list-delivery-companies.md) | read | Retrieves delivery companies from the OTO API. |
| [List Pickup Locations](actions/list-pickup-locations.md) | read | Retrieves pickup locations from the OTO API. |
| [List Sales Channels](actions/list-sales-channels.md) | read | Retrieves sales channels from the OTO API. |
| [Update Box](actions/update-box.md) | update | Updates an existing box in OTO. |

