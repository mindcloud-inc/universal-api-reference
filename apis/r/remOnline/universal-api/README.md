# <img src="https://images.mindcloud.co/apps/icons/rem-online_1776877930031.png" alt="RemOnline logo" width="28" height="28"> RemOnline: Universal API

Manage jobs, clients, inventory, scheduling, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/remOnline/latest
- **Category:** Support / Field Service
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://roapp.io/
- **Vendor API docs:** https://roapp.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Settings](actions/get-company-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remOnline/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves a list of bookings from RemOnline. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Information](actions/get-company-information.md) | read | Retrieves your company information from RemOnline. |

### Company Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read | Retrieves your company settings from RemOnline. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [List Estimates](actions/list-estimates.md) | read | Retrieves a list of estimates from RemOnline. |

### Estimate Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Estimate Statuses](actions/list-estimate-statuses.md) | read | Retrieves a list of estimate statuses from RemOnline. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from RemOnline. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from RemOnline. |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves a list of order statuses from RemOnline. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in RemOnline. |
| [Get Organization By ID](actions/get-organization-by-id.md) | read | Retrieves an organization from RemOnline by ID. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from RemOnline. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in RemOnline. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in RemOnline. |
| [Get Person By ID](actions/get-person-by-id.md) | read | Retrieves a person from RemOnline by ID. |
| [List People](actions/list-people.md) | read | Retrieves a list of people from RemOnline. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in RemOnline. |

