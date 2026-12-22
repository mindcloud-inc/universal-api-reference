# <img src="https://images.mindcloud.co/apps/icons/pass-kit-coupons_1774547524417.png" alt="PassKit Coupons logo" width="28" height="28"> PassKit Coupons: Universal API

PassKit Coupons lets teams create and manage PassKit single-use coupon campaigns, offers, coupons, and coupon analytics through PassKit's coupon APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/passKitCoupons/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://passkit.com/
- **Vendor API docs:** https://docs.passkit.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Void Coupons](actions/bulk-void-coupons.md) | delete |  |
| [Create Coupon](actions/create-coupon.md) | create |  |
| [Get Coupon by External ID](actions/get-coupon-by-external-id.md) | read |  |
| [Get Coupon by ID](actions/get-coupon-by-id.md) | read |  |
| [List Coupons](actions/list-coupons.md) | read |  |
| [Redeem Coupon](actions/redeem-coupon.md) | update |  |
| [Update Coupon](actions/update-coupon.md) | update |  |
| [Update Coupon External Id](actions/update-coupon-external-id.md) | update |  |
| [Update Personal Information](actions/update-personal-information.md) | update |  |
| [Void Coupon](actions/void-coupon.md) | delete |  |

### Coupon Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Campaign](actions/copy-campaign.md) | create |  |
| [Create Coupon Campaign](actions/create-coupon-campaign.md) | create |  |
| [Delete Coupon Campaign](actions/delete-coupon-campaign.md) | delete |  |
| [Get Coupon Campaign](actions/get-coupon-campaign.md) | read |  |
| [List Coupon Campaigns](actions/list-coupon-campaigns.md) | read |  |
| [Update Coupon Campaign](actions/update-coupon-campaign.md) | update |  |

### Coupon Campaign Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coupon Campaign Analytics](actions/get-coupon-campaign-analytics.md) | read |  |

### Coupon Campaign Meta Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meta Keys for a Campaign](actions/get-meta-keys-for-a-campaign.md) | read |  |

### Coupon Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Coupons](actions/count-coupons.md) | read |  |

### Coupon Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon Offer](actions/create-coupon-offer.md) | create |  |
| [Delete Coupon Offer](actions/delete-coupon-offer.md) | delete |  |
| [Get Coupon Offer](actions/get-coupon-offer.md) | read |  |
| [List Coupon Offers](actions/list-coupon-offers.md) | read |  |
| [Update Coupon Offer](actions/update-coupon-offer.md) | update |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |

