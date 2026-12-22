# <img src="https://images.mindcloud.co/apps/icons/yotpo-loyalty-referrals_1774279213928.png" alt="Yotpo Loyalty & Referrals logo" width="28" height="28"> Yotpo Loyalty & Referrals: Universal API

Manage loyalty customers, points, referrals, and redemptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yotpoLoyaltyReferrals/latest
- **Category:** Commerce
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yotpo.com
- **Vendor API docs:** https://loyaltyapi.yotpo.com/reference/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Recently Updated Customers](actions/fetch-recently-updated-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yotpoLoyaltyReferrals/actions/fetch-recently-updated-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Campaigns](actions/get-active-campaigns.md) | read | Retrieves active campaigns from Yotpo Loyalty & Referrals. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer Records](actions/create-or-update-customer-records.md) | update | Creates or updates customer records in Yotpo Loyalty & Referrals. |
| [Fetch Customer Details](actions/fetch-customer-details.md) | read | Retrieves customer details from Yotpo Loyalty & Referrals. |
| [Fetch Recently Updated Customers](actions/fetch-recently-updated-customers.md) | read | Retrieves recently updated customers from Yotpo Loyalty & Referrals. |

### Customer Anniversary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Anniversary](actions/get-customer-anniversary.md) | read | Retrieves a customer's anniversary from Yotpo Loyalty & Referrals. |
| [Remove Customer Anniversary](actions/remove-customer-anniversary.md) | delete | Deletes a customer's anniversary from Yotpo Loyalty & Referrals. |
| [Set or Update Customer Anniversary](actions/set-or-update-customer-anniversary.md) | update | Updates a customer's anniversary in Yotpo Loyalty & Referrals. |

### Customer Birthday

| Action | Operation | Description |
| --- | --- | --- |
| [Set Customer Birthday](actions/set-customer-birthday.md) | update | Updates a customer's birthday in Yotpo Loyalty & Referrals. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Yotpo Loyalty & Referrals. |

### Points Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Customer Points Balance](actions/adjust-customer-points-balance.md) | update | Updates a customer's points balance in Yotpo Loyalty & Referrals. |

### Privacy Data

| Action | Operation | Description |
| --- | --- | --- |
| [Anonymize User](actions/anonymize-user.md) | delete | Deletes and anonymizes user data in Yotpo Loyalty & Referrals. |
| [Check Data Exists](actions/check-data-exists.md) | read | Checks whether user data exists in Yotpo Loyalty & Referrals. |
| [Get User Data](actions/get-user-data.md) | read | Retrieves user data from Yotpo Loyalty & Referrals. |

### Redemption

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Redemption Cancellation](actions/approve-redemption-cancellation.md) | update | Approves a redemption cancellation in Yotpo Loyalty & Referrals. |
| [Create Redemption](actions/create-redemption.md) | create | Creates a redemption in Yotpo Loyalty & Referrals. |

### Redemption Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Redemption Code Data](actions/get-redemption-code-data.md) | read | Retrieves redemption code data from Yotpo Loyalty & Referrals. |
| [Upload Coupon Codes](actions/upload-coupon-codes.md) | create | Uploads coupon codes to Yotpo Loyalty & Referrals. |

### Redemption Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Redemption Options](actions/get-active-redemption-options.md) | read | Retrieves active redemption options from Yotpo Loyalty & Referrals. |

### Referral

| Action | Operation | Description |
| --- | --- | --- |
| [Identify Referrer](actions/identify-referrer.md) | create | Finds or creates a referral link in Yotpo Loyalty & Referrals. |
| [Send Referral Emails](actions/send-referral-emails.md) | create | Sends referral emails from Yotpo Loyalty & Referrals. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund in Yotpo Loyalty & Referrals. |

### Vip Tier

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch VIP Tiers](actions/fetch-vip-tiers.md) | read | Retrieves VIP tiers from Yotpo Loyalty & Referrals. |

