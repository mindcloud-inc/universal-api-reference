# <img src="https://images.mindcloud.co/apps/icons/order-out_1775167665606.png" alt="OrderOut logo" width="28" height="28"> OrderOut: Universal API

OrderOut: Manage restaurant accounts, menus, orders, and delivery operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orderOut/latest
- **Category:** Commerce
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://orderout.co
- **Vendor API docs:** https://developers.orderout.co/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Restaurants](actions/list-restaurants.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/list-restaurants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Restaurants](actions/list-restaurants.md) | read | Lists restaurants in OrderOut. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates an account in OrderOut. |
| [Create Push Menu Webhook](actions/create-push-menu-webhook.md) | create | Creates a push menu webhook in OrderOut. |
| [Create Push Order Webhook](actions/create-push-order-webhook.md) | create | Creates a push order webhook in OrderOut. |
| [Delete Push Menu Webhook](actions/delete-push-menu-webhook.md) | delete | Deletes a push menu webhook from OrderOut. |
| [Delete Push Order Webhook](actions/delete-push-order-webhook.md) | delete | Deletes a push order webhook from OrderOut. |
| [Get Quotes](actions/get-quotes.md) | read | Retrieves delivery quotes from OrderOut. |
| [List Accounts](actions/list-accounts.md) | read | Lists accounts in OrderOut. |
| [Push Order](actions/push-order.md) | create | Pushes an order from a channel to OrderOut. |
| [Update Integration Name](actions/update-integration-name.md) | update | Updates the integration name in OrderOut. |

