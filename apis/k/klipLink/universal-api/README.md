# <img src="https://images.mindcloud.co/apps/icons/klip-link_1775164892263.png" alt="KlipLink logo" width="28" height="28"> KlipLink: Universal API

KlipLink is a link management API for creating, updating, deleting, and listing short links and custom domains.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/klipLink/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://klipl.ink
- **Vendor API docs:** https://docs.klipl.ink/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klipLink/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code](actions/create-qr-code.md) | create |  |
| [Delete Link](actions/delete-link.md) | delete |  |
| [Delete QR Code](actions/delete-qr-code.md) | delete |  |
| [Get QR Code](actions/get-qr-code.md) | read |  |
| [List Domains](actions/list-domains.md) | read |  |
| [List QR Codes](actions/list-qr-codes.md) | read |  |
| [Update QR Code](actions/update-qr-code.md) | update |  |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create |  |
| [Get Link](actions/get-link.md) | read |  |
| [List Links](actions/list-links.md) | read |  |
| [Update Link](actions/update-link.md) | update |  |

