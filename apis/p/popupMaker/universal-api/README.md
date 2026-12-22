# <img src="https://images.mindcloud.co/apps/icons/popup-maker_1775063609180.png" alt="Popup Maker logo" width="28" height="28"> Popup Maker: Universal API

Popup Maker integration built from the provider's verified connect flow and official plugin evidence. Current supported action scope is limited to the authenticated account connection handshake and popup inventory retrieval.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/popupMaker/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://popupmaker.com
- **Vendor API docs:** https://help.popupmaker.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Connect Account and List Popups](actions/connect-account-and-list-popups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Account and List Popups](actions/connect-account-and-list-popups.md) | read | Retrieves connected account details and popups from Popup Maker. |

