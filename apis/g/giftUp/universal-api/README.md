# <img src="https://images.mindcloud.co/apps/icons/gift-up_1773943631663.png" alt="Gift Up logo" width="28" height="28"> Gift Up: Universal API

Sell, manage, and redeem digital gift cards and vouchers through Gift Up.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/giftUp/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.giftup.com
- **Vendor API docs:** https://developer.giftup.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Gift Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gift Card by Code](actions/get-gift-card-by-code.md) | read |  |
| [List Gift Cards](actions/list-gift-cards.md) | read |  |
| [Reactivate Gift Card](actions/reactivate-gift-card.md) | update |  |
| [Redeem Gift Card](actions/redeem-gift-card.md) | update |  |
| [Redeem Gift Card in Full](actions/redeem-gift-card-in-full.md) | update |  |
| [Top Up Gift Card](actions/top-up-gift-card.md) | update |  |
| [Undo Gift Card Redemption](actions/undo-gift-card-redemption.md) | update |  |
| [Update Gift Card](actions/update-gift-card.md) | update |  |
| [Void Gift Card](actions/void-gift-card.md) | update |  |

### Gift Card Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Gift Card Balances](actions/transfer-gift-card-balances.md) | update |  |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Get Item by ID](actions/get-item-by-id.md) | read |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Item Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Group](actions/create-item-group.md) | create |  |
| [Get Item Group by ID](actions/get-item-group-by-id.md) | read |  |
| [List Item Groups](actions/list-item-groups.md) | read |  |
| [Update Item Group](actions/update-item-group.md) | update |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order by ID](actions/get-order-by-id.md) | read |  |

### Report Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Transaction](actions/get-report-transaction.md) | read |  |
| [List Report Transactions](actions/list-report-transactions.md) | read |  |

