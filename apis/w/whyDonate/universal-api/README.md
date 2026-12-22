# <img src="https://images.mindcloud.co/apps/icons/why-donate_1774377378101.png" alt="WhyDonate logo" width="28" height="28"> WhyDonate: Universal API

Create fundraisers, collect donations, and manage donation widgets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whyDonate/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whydonate.com
- **Vendor API docs:** https://helpdesk.whydonate.com/en/category/donation-button-plugin-jwsieg/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Widget Styles](actions/list-widget-styles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Donation Values](actions/get-donation-values.md) | read |  |
| [Get Fundraiser Details](actions/get-fundraiser-details.md) | read |  |
| [Get Widget Donation Values](actions/get-widget-donation-values.md) | read |  |
| [List User Fundraisers](actions/list-user-fundraisers.md) | read |  |

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Status](actions/get-payment-status.md) | read |  |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Widget Shortcodes](actions/list-widget-shortcodes.md) | read |  |
| [List Widget Styles](actions/list-widget-styles.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget Style](actions/get-widget-style.md) | read |  |

