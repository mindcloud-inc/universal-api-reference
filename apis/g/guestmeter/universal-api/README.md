# <img src="https://images.mindcloud.co/apps/icons/guestmeter_1775068507959.png" alt="Guestmeter logo" width="28" height="28"> Guestmeter: Universal API

Send guest satisfaction surveys and retrieve guest feedback data through Guestmeter's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/guestmeter/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.guestmeter.com/
- **Vendor API docs:** https://www.guestmeter.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Guests](actions/list-guests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/guestmeter/actions/list-guests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Guest Satisfaction Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guest](actions/get-guest.md) | read | Retrieves guest details from Guestmeter. |
| [List Guests](actions/list-guests.md) | read | Retrieves guests from Guestmeter. |
| [Send Survey](actions/send-survey.md) | create | Creates a guest survey request in Guestmeter. |

