# <img src="https://images.mindcloud.co/apps/icons/soundee_1773840122756.png" alt="Soundee logo" width="28" height="28"> Soundee: Universal API

Soundee is a social music platform that connects artists with producers and offers eCommerce and marketing tools for producers who sell beats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/soundee/latest
- **Category:** Commerce
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://soundee.com
- **Vendor API docs:** https://soundee.readme.io/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/soundee/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your Soundee producer account details. |

### Cart Abandonment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cart Abandonment](actions/get-cart-abandonment.md) | read | Retrieves an abandoned cart from Soundee by ID or token. |
| [List Cart Abandonments](actions/list-cart-abandonments.md) | read | Retrieves abandoned cart records from Soundee. |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in Soundee. |
| [Get Coupon](actions/get-coupon.md) | read | Retrieves a coupon code from Soundee. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves your coupon codes from Soundee. |
| [Update Coupon](actions/update-coupon.md) | update | Updates an existing coupon in Soundee. |

### Email Capture

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Captures](actions/list-email-captures.md) | read | Retrieves captured email records from Soundee. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction record from Soundee. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves your transaction records from Soundee. |

