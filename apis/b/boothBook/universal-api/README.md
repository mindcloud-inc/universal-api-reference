# <img src="https://images.mindcloud.co/apps/icons/booth-book_1774628832644.png" alt="BoothBook logo" width="28" height="28"> BoothBook: Universal API

BoothBook is an event-booking platform for booth and event businesses. This draft wrapper exposes the currently documented BoothBook developer API for account and booking reads and remains blocked on live BoothBook API ingress verification.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boothBook/latest
- **Category:** Commerce
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://boothbook.com/
- **Vendor API docs:** https://v1-support.boothbook.com/article/developer-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from BoothBook. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from BoothBook. |

