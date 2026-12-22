# <img src="https://images.mindcloud.co/apps/icons/gumroad_1773241473406.png" alt="Gumroad logo" width="28" height="28"> Gumroad: Universal API

Sell products and manage Gumroad sales

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gumroad/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gumroad.com
- **Vendor API docs:** https://gumroad.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Gumroad. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from Gumroad. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields for a Gumroad product. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in Gumroad. |

### Offer Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offer Code](actions/create-offer-code.md) | create | Creates a new offer code in Gumroad. |
| [Delete Offer Code](actions/delete-offer-code.md) | delete | Deletes an existing offer code from Gumroad. |
| [Get Offer Code](actions/get-offer-code.md) | read | Retrieves an offer code from Gumroad. |
| [List Offer Codes](actions/list-offer-codes.md) | read | Retrieves offer codes for a Gumroad product. |
| [Update Offer Code](actions/update-offer-code.md) | update | Updates an existing offer code in Gumroad. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payout](actions/get-payout.md) | read | Retrieves a payout from Gumroad. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from Gumroad. |
| [List Upcoming Payouts](actions/list-upcoming-payouts.md) | read | Retrieves upcoming payouts from Gumroad. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Product](actions/disable-product.md) | update | Disables a product in Gumroad. |
| [Enable Product](actions/enable-product.md) | update | Enables a product in Gumroad. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Gumroad. |
| [List Products](actions/list-products.md) | read | Retrieves products from Gumroad. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale](actions/get-sale.md) | read | Retrieves a sale from Gumroad. |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Gumroad. |
| [Mark Sale as Shipped](actions/mark-sale-as-shipped.md) | update | Marks a sale as shipped in Gumroad. |
| [Refund Sale](actions/refund-sale.md) | update | Refunds a sale in Gumroad. |
| [Resend Sale Receipt](actions/resend-sale-receipt.md) | create | Resends a sale receipt from Gumroad. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Gumroad. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers for a Gumroad product. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from Gumroad. |

