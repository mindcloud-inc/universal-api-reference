# <img src="https://images.mindcloud.co/apps/icons/serviceminder_1782741161502.png" alt="serviceminder.io logo" width="28" height="28"> serviceminder.io: Universal API

ServiceMinder is a field-service and franchise management platform for scheduling, contacts, proposals, invoices, and service operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/serviceminderio/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://serviceminder.com/
- **Vendor API docs:** https://serviceminder.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Echo](actions/test-echo.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/test-echo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Find Appointment](actions/find-appointment.md) | read | Retrieves an appointment from ServiceMinder by ID. |
| [Query Appointments](actions/query-appointments.md) | read | Finds appointments in ServiceMinder by date, contact, or agent. |

### Appointment Slot

| Action | Operation | Description |
| --- | --- | --- |
| [Search Appointment Slots](actions/search-appointment-slots.md) | read | Finds appointment slots in ServiceMinder by date range and service. |

### Blog

| Action | Operation | Description |
| --- | --- | --- |
| [Find Blogs](actions/find-blogs.md) | read | Finds blogs in ServiceMinder by search term. |
| [Get Blog](actions/get-blog.md) | read | Retrieves a blog from ServiceMinder. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Campaigns](actions/list-channel-campaigns.md) | read | Retrieves channel campaigns from ServiceMinder. |

### Cancel Reason

| Action | Operation | Description |
| --- | --- | --- |
| [List Cancel Reasons](actions/list-cancel-reasons.md) | read | Retrieves cancel reasons from ServiceMinder. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from ServiceMinder. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in ServiceMinder by name, email, phone, or address. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves tags for a contact from ServiceMinder. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from ServiceMinder. |

### Data Subscriber Download

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Subscriber Download](actions/get-data-subscriber-download.md) | read | Retrieves a data subscriber download from ServiceMinder. |

### Data Subscriber Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Data Subscriber Events](actions/fetch-data-subscriber-events.md) | read | Retrieves data subscriber events from ServiceMinder. |

### Data Subscriber Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Subscriber Forecasts](actions/get-data-subscriber-forecasts.md) | read | Retrieves data subscriber forecasts from ServiceMinder. |

### Download

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download](actions/get-download.md) | read | Retrieves a download from ServiceMinder. |

### Feature

| Action | Operation | Description |
| --- | --- | --- |
| [List Features](actions/list-features.md) | read | Retrieves available features from ServiceMinder. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from ServiceMinder by ID. |
| [Query Invoices](actions/query-invoices.md) | read | Finds invoices in ServiceMinder by date range. |

### Lead Source Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Source Categories](actions/list-lead-source-categories.md) | read | Retrieves lead source categories from ServiceMinder. |

### Named Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Named Tax Rates](actions/list-named-tax-rates.md) | read | Retrieves named tax rates from ServiceMinder. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization details from ServiceMinder. |
| [Query Organizations](actions/query-organizations.md) | read | Finds organizations in ServiceMinder by name. |

### Part

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Details](actions/get-part-details.md) | read | Retrieves part details from ServiceMinder. |

### Part Dimension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Dimensions](actions/get-part-dimensions.md) | read | Retrieves part dimensions from ServiceMinder. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Query Payments](actions/query-payments.md) | read | Finds payments in ServiceMinder by date range. |

### Proposal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Proposal Details](actions/get-proposal-details.md) | read | Retrieves proposal details from ServiceMinder. |
| [Query Proposals](actions/query-proposals.md) | read | Finds proposals in ServiceMinder by date range. |

### Proposal Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Proposal Templates](actions/list-proposal-templates.md) | read | Retrieves proposal templates from ServiceMinder. |

### Radius City

| Action | Operation | Description |
| --- | --- | --- |
| [List Radius Cities](actions/list-radius-cities.md) | read | Retrieves radius cities from ServiceMinder. |

### Radius Postal Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Radius Postal Codes](actions/list-radius-postal-codes.md) | read | Retrieves radius postal codes from ServiceMinder. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Details](actions/get-service-details.md) | read | Retrieves service details from ServiceMinder. |
| [List Services](actions/list-services.md) | read | Retrieves services from ServiceMinder. |

### Service Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Agents](actions/list-service-agents.md) | read | Retrieves service agents from ServiceMinder. |

### Test Echo

| Action | Operation | Description |
| --- | --- | --- |
| [Test Echo](actions/test-echo.md) | read | Retrieves a test echo response from ServiceMinder. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from ServiceMinder. |

