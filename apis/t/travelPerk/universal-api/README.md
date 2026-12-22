# <img src="https://images.mindcloud.co/apps/icons/perkicon_1777065378291.png" alt="TravelPerk logo" width="28" height="28"> TravelPerk: Universal API

Manage TravelPerk invoices, trips, bookings, users, and cost centers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/travelPerk/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.perk.com
- **Vendor API docs:** https://developers.perk.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Invoice Lines](actions/list-invoice-lines.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/list-invoice-lines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Cost Centers

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Users to Cost Center](actions/assign-users-to-cost-center.md) | update | Assigns users to a cost center in TravelPerk. |
| [Create Cost Center](actions/create-cost-center.md) | create | Creates a new cost center in TravelPerk. |
| [Get Cost Center](actions/get-cost-center.md) | read | Retrieves a cost center from TravelPerk. |
| [List Cost Centers](actions/list-cost-centers.md) | read | Retrieves cost centers from TravelPerk. |
| [Update Cost Center](actions/update-cost-center.md) | update | Updates an existing cost center in TravelPerk. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trip Custom Fields](actions/get-trip-custom-fields.md) | read | Retrieves trip custom fields from TravelPerk. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice PDF](actions/get-invoice-pdf.md) | read | Retrieves an invoice PDF from TravelPerk. |

### Invoice Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Lines](actions/list-invoice-lines.md) | read | Retrieves invoice lines from TravelPerk. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from TravelPerk. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from TravelPerk. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trip](actions/get-trip.md) | read | Retrieves a trip from TravelPerk. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves booking information from TravelPerk. |
| [List Invoice Profiles](actions/list-invoice-profiles.md) | read | Retrieves invoice profiles from TravelPerk. |
| [List Trips](actions/list-trips.md) | read | Retrieves trips from TravelPerk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create SCIM User](actions/create-scim-user.md) | create | Creates a new SCIM user in TravelPerk. |
| [Delete SCIM User](actions/delete-scim-user.md) | delete | Deletes an existing SCIM user from TravelPerk. |
| [Get SCIM User](actions/get-scim-user.md) | read | Retrieves a SCIM user from TravelPerk. |
| [List SCIM Users](actions/list-scim-users.md) | read | Retrieves SCIM users from TravelPerk. |
| [List Users](actions/list-users.md) | read | Retrieves user information from TravelPerk. |
| [Update SCIM User](actions/update-scim-user.md) | update | Updates an existing SCIM user in TravelPerk. |

