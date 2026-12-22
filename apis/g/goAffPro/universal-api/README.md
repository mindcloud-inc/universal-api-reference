# <img src="https://images.mindcloud.co/apps/icons/icon-square_1776102031900.png" alt="GoAffPro logo" width="28" height="28"> GoAffPro: Universal API

Manage affiliates, orders, payouts, and referral activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goAffPro/latest
- **Category:** Marketing / Advertising
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://goaffpro.com/
- **Vendor API docs:** https://api.goaffpro.com/docs/admin/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Affiliates](actions/list-affiliates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-affiliates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Affiliate Customer Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Affiliate Customer Connections](actions/list-affiliate-customer-connections.md) | read | Retrieves affiliate customer connections from GoAffPro. |

### Affiliates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Affiliate](actions/create-affiliate.md) | create | Creates a new affiliate in GoAffPro. |
| [List Affiliates](actions/list-affiliates.md) | read | Retrieves a list of affiliates from GoAffPro. |
| [Search Affiliates](actions/search-affiliates.md) | read | Finds affiliates in GoAffPro by keyword. |
| [Update Affiliate](actions/update-affiliate.md) | update | Updates an existing affiliate in GoAffPro. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [List Affiliate Coupons](actions/list-affiliate-coupons.md) | read | Retrieves an affiliate's coupons from GoAffPro. |
| [List Coupon Codes](actions/list-coupon-codes.md) | read | Retrieves assigned coupon codes from GoAffPro. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves configured affiliate groups from GoAffPro. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a manual affiliate order and commission in GoAffPro. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of affiliate orders from GoAffPro. |
| [Recalculate Order Commission](actions/recalculate-order-commission.md) | update | Recalculates commission for an order in GoAffPro. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in GoAffPro. |

### Payment Requests

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Requests](actions/list-payment-requests.md) | read | Retrieves affiliate payment requests from GoAffPro. |
| [Update Payment Request](actions/update-payment-request.md) | update | Updates an affiliate payment request in GoAffPro. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Request](actions/create-payment-request.md) | create | Creates a new payment request in GoAffPro. |
| [List Payments](actions/list-payments.md) | read | Retrieves payment history entries from GoAffPro. |

### Payouts

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Payouts](actions/list-pending-payouts.md) | read | Retrieves pending affiliate payouts from GoAffPro. |

### Referral Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List Affiliate Referral Codes](actions/list-affiliate-referral-codes.md) | read | Retrieves an affiliate's referral codes from GoAffPro. |
| [Replace Affiliate Referral Codes](actions/replace-affiliate-referral-codes.md) | update | Replaces an affiliate's referral codes in GoAffPro. |

### Rewards

| Action | Operation | Description |
| --- | --- | --- |
| [Give Reward](actions/give-reward.md) | create | Creates a reward for an affiliate in GoAffPro. |
| [List Rewards](actions/list-rewards.md) | read | Retrieves a list of affiliate rewards from GoAffPro. |
| [Update Reward](actions/update-reward.md) | update | Updates an existing reward in GoAffPro. |

### Traffic

| Action | Operation | Description |
| --- | --- | --- |
| [List Traffic](actions/list-traffic.md) | read | Retrieves affiliate traffic data from GoAffPro. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transaction log entries from GoAffPro. |

### Unpaid Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Unpaid Transactions](actions/list-unpaid-transactions.md) | read | Retrieves unpaid affiliate transactions from GoAffPro. |

