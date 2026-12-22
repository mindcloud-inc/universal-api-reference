# <img src="https://images.mindcloud.co/apps/icons/payhip_1773343520843.png" alt="Payhip logo" width="28" height="28"> Payhip: Universal API

Manage Payhip coupons and license keys

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/payhip/latest
- **Category:** Commerce
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://payhip.com
- **Vendor API docs:** https://payhip.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Coupons](actions/list-coupons.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payhip/actions/list-coupons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in Payhip. |
| [Get Coupon](actions/get-coupon.md) | read | Retrieves a coupon from Payhip by ID. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves a paginated list of coupons from Payhip. |

### License Key

| Action | Operation | Description |
| --- | --- | --- |
| [Decrease License Usage](actions/decrease-license-usage.md) | update | Decreases a Payhip license key usage count. |
| [Disable License Key](actions/disable-license-key.md) | update | Disables an existing license key in Payhip. |
| [Enable License Key](actions/enable-license-key.md) | update | Enables an existing license key in Payhip. |
| [Increase License Usage](actions/increase-license-usage.md) | update | Increases a Payhip license key usage count. |
| [Verify License Key](actions/verify-license-key.md) | read | Verifies a Payhip license key and returns its details. |

