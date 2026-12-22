# <img src="https://images.mindcloud.co/apps/icons/reg-fox_1775251375377.png" alt="RegFox logo" width="28" height="28"> RegFox: Universal API

RegFox is an event registration and ticketing platform for forms, orders, registrants, tickets, subscriptions, customers, memberships, coupons, inventory, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/regFox/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.regfox.com/
- **Vendor API docs:** https://docs.webconnex.io/api/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/regFox/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a coupon in the RegFox account. |
| [Delete Coupon](actions/delete-coupon.md) | delete | Deletes an existing coupon from the RegFox account. |
| [Get Coupon](actions/get-coupon.md) | read | Retrieves coupon details from the RegFox account. |
| [List Form Coupons](actions/list-form-coupons.md) | read | Retrieves coupons for a RegFox form. |
| [List Global Coupons](actions/list-global-coupons.md) | read | Retrieves global coupons from the RegFox account. |
| [Update Coupon](actions/update-coupon.md) | update | Updates an existing coupon in the RegFox account. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves customer details from the RegFox account. |
| [Search Customers](actions/search-customers.md) | read | Finds matching customers in the RegFox account. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Retrieves the RegFox API healthcheck response. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves form details from the RegFox account. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from the RegFox account. |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Inventory](actions/list-form-inventory.md) | read | Retrieves inventory items for a RegFox form. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Get Membership](actions/get-membership.md) | read | Retrieves membership details from the RegFox account. |
| [Search Memberships](actions/search-memberships.md) | read | Finds matching memberships in the RegFox account. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves order details from the RegFox account. |
| [Search Orders](actions/search-orders.md) | read | Finds matching orders in the RegFox account. |

### Registrant

| Action | Operation | Description |
| --- | --- | --- |
| [Check In Registrant](actions/check-in-registrant.md) | update | Checks in a registrant in the RegFox account. |
| [Get Registrant](actions/get-registrant.md) | read | Retrieves registrant details from the RegFox account. |
| [Search Registrants](actions/search-registrants.md) | read | Finds matching registrants in the RegFox account. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves subscription details from the RegFox account. |
| [Search Subscriptions](actions/search-subscriptions.md) | read | Finds matching subscriptions in the RegFox account. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves ticket details from the RegFox account. |
| [Search Tickets](actions/search-tickets.md) | read | Finds matching tickets in the RegFox account. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves transaction details from the RegFox account. |
| [Search Transactions](actions/search-transactions.md) | read | Finds matching transactions in the RegFox account. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in the RegFox account. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from the RegFox account. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook details from the RegFox account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from the RegFox account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in the RegFox account. |

