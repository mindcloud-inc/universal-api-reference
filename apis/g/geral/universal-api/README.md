# <img src="https://images.mindcloud.co/apps/icons/geral_1776106463698.png" alt="Geral logo" width="28" height="28"> Geral: Universal API

Manage links, QR codes, analytics, and custom domains

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/geral/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ger.al/
- **Vendor API docs:** https://ger.al/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Logs](actions/list-account-logs.md) | read | Retrieves account logs from Geral. |

### Collected Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collected Data](actions/get-collected-data.md) | read | Retrieves collected data from Geral by ID. |
| [List Collected Data](actions/list-collected-data.md) | read | Retrieves collected data from Geral. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes a custom domain from Geral. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a custom domain from Geral by ID. |
| [List Domains](actions/list-domains.md) | read | Retrieves custom domains from Geral. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Link](actions/delete-link.md) | delete | Deletes a link from Geral. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from Geral by ID. |
| [List Links](actions/list-links.md) | read | Retrieves links from Geral. |

### Notification Handler

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Handler](actions/get-notification-handler.md) | read | Retrieves a notification handler from Geral by ID. |
| [List Notification Handlers](actions/list-notification-handlers.md) | read | Retrieves notification handlers from Geral. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment](actions/get-payment.md) | read | Retrieves an account payment from Geral by ID. |
| [List Payments](actions/list-payments.md) | read | Retrieves account payments from Geral. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Pixel](actions/delete-pixel.md) | delete | Deletes a pixel from Geral. |
| [Get Pixel](actions/get-pixel.md) | read | Retrieves a pixel from Geral by ID. |
| [List Pixels](actions/list-pixels.md) | read | Retrieves pixels from Geral. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Delete QR Code](actions/delete-qr-code.md) | delete | Deletes a QR code from Geral. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from Geral by ID. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from Geral. |

### Splash Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Splash Page](actions/get-splash-page.md) | read | Retrieves a splash page from Geral by ID. |
| [List Splash Pages](actions/list-splash-pages.md) | read | Retrieves splash pages from Geral. |

### Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Statistics](actions/get-link-statistics.md) | read | Retrieves statistics for a link in Geral. |
| [List Statistics](actions/list-statistics.md) | read | Retrieves account statistics from Geral. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from Geral. |

