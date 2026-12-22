# <img src="https://images.mindcloud.co/apps/icons/jmp-to_1776201299212.png" alt="JmpTo logo" width="28" height="28"> JmpTo: Universal API

Create, organize, and track short links, campaigns, channels, pixels, branded domains, and QR codes in JmpTo.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jmpTo/latest
- **Category:** Marketing
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jmpto.net
- **Vendor API docs:** https://jmpto.net/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from JmpTo. |

### Branded Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Branded Domains](actions/list-branded-domains.md) | read | Retrieves branded domains from JmpTo. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Link to Campaign](actions/assign-link-to-campaign.md) | update | Assigns a link to a campaign in JmpTo. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in JmpTo. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from JmpTo. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from JmpTo. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in JmpTo. |

### Channel Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Items](actions/list-channel-items.md) | read | Retrieves items from a channel in JmpTo. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Item to Channel](actions/assign-item-to-channel.md) | update | Assigns an item to a channel in JmpTo. |
| [Create Channel](actions/create-channel.md) | create | Creates a channel in JmpTo. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes an existing channel from JmpTo. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from JmpTo. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in JmpTo. |

### Cta Overlay

| Action | Operation | Description |
| --- | --- | --- |
| [List CTA Overlays](actions/list-cta-overlays.md) | read | Retrieves CTA overlays from JmpTo. |

### Custom Splash Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Splash Pages](actions/list-custom-splash-pages.md) | read | Retrieves custom splash pages from JmpTo. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from JmpTo. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from JmpTo. |
| [List Links](actions/list-links.md) | read | Retrieves links from JmpTo. |
| [Shorten Link](actions/shorten-link.md) | create | Creates a shortened link in JmpTo. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in JmpTo. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pixel](actions/create-pixel.md) | create | Creates a pixel in JmpTo. |
| [Delete Pixel](actions/delete-pixel.md) | delete | Deletes an existing pixel from JmpTo. |
| [List Pixels](actions/list-pixels.md) | read | Retrieves pixels from JmpTo. |
| [Update Pixel](actions/update-pixel.md) | update | Updates an existing pixel in JmpTo. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code](actions/create-qr-code.md) | create | Creates a QR code in JmpTo. |
| [Delete QR Code](actions/delete-qr-code.md) | delete | Deletes an existing QR code from JmpTo. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from JmpTo. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from JmpTo. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates an existing QR code in JmpTo. |

