# <img src="https://images.mindcloud.co/apps/icons/envoy-for-visitors_1774370998088.png" alt="Envoy for Visitors logo" width="28" height="28"> Envoy for Visitors: Universal API

Connect Envoy visitor and workplace data to read locations, employees, flows, entries, invites, and work schedules from Cirra.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/envoyForVisitors/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://envoy.com
- **Vendor API docs:** https://developers.envoy.com/hub/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoyForVisitors/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from Envoy for Visitors. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from Envoy for Visitors. |
| [List Employees](actions/list-employees.md) | read | Finds employees in Envoy for Visitors. |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create | Creates a new entry in Envoy for Visitors. |
| [Get Entry](actions/get-entry.md) | read | Retrieves an entry from Envoy for Visitors. |
| [List Entries](actions/list-entries.md) | read | Finds entries in Envoy for Visitors. |
| [Update Entry](actions/update-entry.md) | update | Updates an existing entry in Envoy for Visitors. |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flow](actions/get-flow.md) | read | Retrieves a flow from Envoy for Visitors. |
| [List Flows](actions/list-flows.md) | read | Finds flows in Envoy for Visitors. |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Check In Invite](actions/check-in-invite.md) | update | Checks in a visitor from an invite in Envoy for Visitors. |
| [Create Invite](actions/create-invite.md) | create | Creates a new invite in Envoy for Visitors. |
| [Delete Invite](actions/delete-invite.md) | delete | Deletes an existing invite from Envoy for Visitors. |
| [Get Invite](actions/get-invite.md) | read | Retrieves an invite from Envoy for Visitors. |
| [List Invites](actions/list-invites.md) | read | Finds invites in Envoy for Visitors. |
| [Update Invite](actions/update-invite.md) | update | Updates an existing invite in Envoy for Visitors. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location from Envoy for Visitors. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Envoy for Visitors. |

### Recurring Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recurring Invite](actions/create-recurring-invite.md) | create | Creates a new recurring invite in Envoy for Visitors. |
| [Get Recurring Invite](actions/get-recurring-invite.md) | read | Retrieves a recurring invite from Envoy for Visitors. |
| [Update Recurring Invite](actions/update-recurring-invite.md) | update | Updates an existing recurring invite in Envoy for Visitors. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Check In Work Schedule](actions/check-in-work-schedule.md) | update | Checks in a work schedule in Envoy for Visitors. |
| [Check Out Work Schedule](actions/check-out-work-schedule.md) | update | Checks out a work schedule in Envoy for Visitors. |
| [Create Work Schedule](actions/create-work-schedule.md) | create | Creates a new work schedule in Envoy for Visitors. |
| [List Work Schedules](actions/list-work-schedules.md) | read | Retrieves work schedules from Envoy for Visitors. |

