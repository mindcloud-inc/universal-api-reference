# <img src="https://images.mindcloud.co/apps/icons/r-1_1776712233391.png" alt="Recut URL Shortener logo" width="28" height="28"> Recut URL Shortener: Universal API

Manage branded links, QR codes, and click tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recutURLShortener/latest
- **Category:** Marketing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recut.in
- **Vendor API docs:** https://app.recut.in/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recutURLShortener/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Recut URL Shortener. |
| [Update Account](actions/update-account.md) | update | Updates account details in Recut URL Shortener. |

### Branded Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Branded Domain](actions/create-branded-domain.md) | create | Creates a branded domain in Recut URL Shortener. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing branded domain from Recut URL Shortener. |
| [List Branded Domains](actions/list-branded-domains.md) | read | Retrieves branded domains from Recut URL Shortener. |
| [Update Domain](actions/update-domain.md) | update | Updates an existing branded domain in Recut URL Shortener. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Link To Campaign](actions/assign-link-to-campaign.md) | create | Assigns a link to a campaign in Recut URL Shortener. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in Recut URL Shortener. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Recut URL Shortener. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Recut URL Shortener. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Recut URL Shortener. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Item To Channel](actions/assign-item-to-channel.md) | create | Assigns an item to a channel in Recut URL Shortener. |
| [Create Channel](actions/create-channel.md) | create | Creates a channel in Recut URL Shortener. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes an existing channel from Recut URL Shortener. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Recut URL Shortener. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in Recut URL Shortener. |

### Cta Overlay

| Action | Operation | Description |
| --- | --- | --- |
| [List CTA Overlays](actions/list-cta-overlays.md) | read | Retrieves CTA overlays from Recut URL Shortener. |

### Custom Splash

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Splash](actions/list-custom-splash.md) | read | Retrieves custom splash pages from Recut URL Shortener. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files from Recut URL Shortener. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Recut URL Shortener. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Items](actions/list-channel-items.md) | read | Retrieves items from a channel in Recut URL Shortener. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Recut URL Shortener. |
| [Get Link](actions/get-link.md) | read | Retrieves link details from Recut URL Shortener. |
| [List Links](actions/list-links.md) | read | Retrieves links from Recut URL Shortener. |
| [Shorten Link](actions/shorten-link.md) | create | Creates a shortened link in Recut URL Shortener. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Recut URL Shortener. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pixel](actions/create-pixel.md) | create | Creates a tracking pixel in Recut URL Shortener. |
| [Delete Pixel](actions/delete-pixel.md) | delete | Deletes an existing tracking pixel from Recut URL Shortener. |
| [List Pixels](actions/list-pixels.md) | read | Retrieves tracking pixels from Recut URL Shortener. |
| [Update Pixel](actions/update-pixel.md) | update | Updates an existing tracking pixel in Recut URL Shortener. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code](actions/create-qr-code.md) | create | Creates a QR code in Recut URL Shortener. |
| [Delete QR Code](actions/delete-qr-code.md) | delete | Deletes an existing QR code from Recut URL Shortener. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves QR code details from Recut URL Shortener. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from Recut URL Shortener. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates an existing QR code in Recut URL Shortener. |

