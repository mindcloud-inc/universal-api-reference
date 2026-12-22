# <img src="https://images.mindcloud.co/apps/icons/zoho-fsm_1773941020296.png" alt="Zoho FSM logo" width="28" height="28"> Zoho FSM: Universal API

Zoho FSM helps teams manage field service requests, work orders, appointments, contacts, companies, and estimates through Zoho's field service API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoFSM/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/fsm/
- **Vendor API docs:** https://www.zoho.com/fsm/developer/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Requests](actions/list-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/list-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Zoho FSM. |
| [Get Company](actions/get-company.md) | read | Retrieves company details from Zoho FSM. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Zoho FSM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Zoho FSM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact details from Zoho FSM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Zoho FSM. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in Zoho FSM. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves estimate details from Zoho FSM. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from Zoho FSM. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Request](actions/create-request.md) | create | Creates a new request in Zoho FSM. |
| [Get Request](actions/get-request.md) | read | Retrieves request details from Zoho FSM. |
| [List Requests](actions/list-requests.md) | read | Retrieves requests from Zoho FSM. |
| [Update Request](actions/update-request.md) | update | Updates an existing request in Zoho FSM. |

### Request Transition

| Action | Operation | Description |
| --- | --- | --- |
| [List Request Transitions](actions/list-request-transitions.md) | read | Retrieves available request transitions from Zoho FSM. |
| [Perform Request Transition](actions/perform-request-transition.md) | update | Performs a request blueprint transition in Zoho FSM. |

### Service Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Appointment](actions/create-service-appointment.md) | create | Creates a new service appointment in Zoho FSM. |
| [List Service Appointments](actions/list-service-appointments.md) | read | Retrieves service appointments from Zoho FSM. |
| [Update Service Appointment](actions/update-service-appointment.md) | update | Updates an existing service appointment in Zoho FSM. |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Order](actions/create-work-order.md) | create | Creates a new work order in Zoho FSM. |
| [Get Work Order](actions/get-work-order.md) | read | Retrieves work order details from Zoho FSM. |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves work orders from Zoho FSM. |
| [Update Work Order](actions/update-work-order.md) | update | Updates an existing work order in Zoho FSM. |

### Work Order Transition

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Order Transitions](actions/list-work-order-transitions.md) | read | Retrieves available work order transitions from Zoho FSM. |
| [Perform Work Order Transition](actions/perform-work-order-transition.md) | update | Performs a work order blueprint transition in Zoho FSM. |

