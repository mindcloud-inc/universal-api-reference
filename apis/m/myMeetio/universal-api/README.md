# <img src="https://images.mindcloud.co/apps/icons/my-meetio_1776093920820.png" alt="MyMeet.io logo" width="28" height="28"> MyMeet.io: Universal API

Appointment scheduling and booking platform for managing meeting topics, availability, and public booking pages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myMeetio/latest
- **Category:** Productivity / Scheduling
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mymeet.io
- **Vendor API docs:** https://app.mymeet.io/admin/integrations/api/view-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bookings](actions/list-bookings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myMeetio/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read |  |

