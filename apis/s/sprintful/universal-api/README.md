# <img src="https://images.mindcloud.co/apps/icons/images-18_1774636102939.png" alt="Sprintful logo" width="28" height="28"> Sprintful: Universal API

Manage booking pages, availability, and bookings in Sprintful

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sprintful/latest
- **Category:** Productivity / Scheduling
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sprintful.com
- **Vendor API docs:** https://support.sprintful.com/category/96-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprintful/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves booking page availability from Sprintful. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking event from Sprintful. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves booking events available in Sprintful. |

### Booking Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Pages](actions/list-pages.md) | read | Retrieves booking pages available in Sprintful. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a booking page from Sprintful. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Sprintful. |

