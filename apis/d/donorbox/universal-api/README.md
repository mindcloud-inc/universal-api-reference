# <img src="https://images.mindcloud.co/apps/icons/donorbox_1773263176546.png" alt="Donorbox logo" width="28" height="28"> Donorbox: Universal API

Donorbox: Manage campaigns, donors, plans, and donation records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/donorbox/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://donorbox.org
- **Vendor API docs:** https://github.com/donorbox/donorbox-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/donorbox/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (7)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Donorbox. |

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [List Donations](actions/list-donations.md) | read | Retrieves donations from Donorbox. |

### Donor

| Action | Operation | Description |
| --- | --- | --- |
| [List Donors](actions/list-donors.md) | read | Retrieves donors from Donorbox. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Donorbox. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from Donorbox. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchases](actions/list-purchases.md) | read | Retrieves event ticket purchases from Donorbox. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Donorbox. |

