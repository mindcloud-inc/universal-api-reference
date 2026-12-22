# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1775817882065.png" alt="Shippify logo" width="28" height="28"> Shippify: Universal API

Plan, route, and manage delivery operations with the Shippify API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shippify/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shippify.co/
- **Vendor API docs:** https://docs.shippify.co/developers/en/shippify-api/first-steps

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves the list of supported countries from Shippify. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Change Delivery Status](actions/change-delivery-status.md) | update | Updates a delivery status in Shippify. |
| [Create Deliveries](actions/create-deliveries.md) | create | Creates up to 100 deliveries in Shippify. |
| [Get Delivery Information](actions/get-delivery-information.md) | read | Retrieves delivery details from Shippify by ID or reference. |
| [Update Delivery](actions/update-delivery.md) | update | Updates delivery details in Shippify by ID or reference. |
| [Update Pickup Point](actions/update-pickup-point.md) | update | Updates pickup details for deliveries in Shippify. |

### Delivery Label

| Action | Operation | Description |
| --- | --- | --- |
| [Print Delivery Labels](actions/print-delivery-labels.md) | read | Retrieves PDF delivery labels from Shippify. |

### Delivery Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Delivery Quotes](actions/get-delivery-quotes.md) | read | Retrieves delivery quotes from Shippify for up to 100 deliveries. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Add Deliveries To Route](actions/add-deliveries-to-route.md) | update | Adds deliveries to an existing route in Shippify. |
| [Break Route](actions/break-route.md) | delete | Deletes routes in Shippify and returns deliveries to processing. |
| [Change Route Status](actions/change-route-status.md) | update | Updates a route status in Shippify. |
| [Create Route](actions/create-route.md) | create | Creates delivery routes in Shippify asynchronously. |
| [Get Route Information](actions/get-route-information.md) | read | Retrieves route details from Shippify by route or delivery ID. |
| [Remove Deliveries From Route](actions/remove-deliveries-from-route.md) | update | Removes deliveries from an existing route in Shippify. |

### Tracking Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking Link](actions/get-tracking-link.md) | read | Retrieves a secure delivery tracking link from Shippify. |

