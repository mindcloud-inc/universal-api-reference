# <img src="https://images.mindcloud.co/apps/icons/p-imms_1774897000373.png" alt="PIMMS logo" width="28" height="28"> PIMMS: Universal API

Create deep links and track conversions, analytics, and referrals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pIMMS/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pimms.io
- **Vendor API docs:** https://pimms.apidocumentation.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve QR Code](actions/retrieve-qr-code.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pIMMS/actions/retrieve-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (7)

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Analytics](actions/retrieve-analytics.md) | read | Retrieves filtered analytics metrics from PIMMS. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Track Lead](actions/track-lead.md) | create | Creates a new tracked lead event in PIMMS. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a new deep link in PIMMS. |
| [Upsert Link](actions/upsert-link.md) | update | Updates an existing deep link in PIMMS, or creates one. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve QR Code](actions/retrieve-qr-code.md) | read | Retrieves a QR code image from PIMMS. |

### Referrals Embed Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Referrals Embed Token](actions/create-referrals-embed-token.md) | create | Creates a new referrals embed token in PIMMS. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Track Sale](actions/track-sale.md) | create | Creates a new tracked sale event in PIMMS. |

