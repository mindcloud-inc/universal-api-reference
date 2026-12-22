# <img src="https://images.mindcloud.co/apps/icons/halo-service-solutions_1773952976672.png" alt="Halo Service Solutions logo" width="28" height="28"> Halo Service Solutions: Universal API

Manage Halo tickets, customers, sites, and users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/haloServiceSolutions/latest
- **Category:** Support / Ticketing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://usehalo.com/halopsa
- **Vendor API docs:** https://usehalo.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Agent](actions/get-current-agent.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/get-current-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in Halo Service Solutions. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from Halo Service Solutions. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from Halo Service Solutions. |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Halo Service Solutions. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment from Halo Service Solutions. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from Halo Service Solutions. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset](actions/create-asset.md) | create | Creates a new asset in Halo Service Solutions. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from Halo Service Solutions. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Halo Service Solutions. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Halo Service Solutions. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Halo Service Solutions. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Halo Service Solutions. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Halo Service Solutions. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Halo Service Solutions. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Halo Service Solutions. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Halo Service Solutions. |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Halo Service Solutions. |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from Halo Service Solutions. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Halo Service Solutions. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Halo Service Solutions. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Halo Service Solutions. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Halo Service Solutions. |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from Halo Service Solutions. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Halo Service Solutions. |

### Request For Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quotation](actions/create-quotation.md) | create | Creates a new quotation in Halo Service Solutions. |
| [Get Quotation](actions/get-quotation.md) | read | Retrieves a quotation from Halo Service Solutions. |
| [List Quotations](actions/list-quotations.md) | read | Retrieves quotations from Halo Service Solutions. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a new sales order in Halo Service Solutions. |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Halo Service Solutions. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Halo Service Solutions. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Halo Service Solutions. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Halo Service Solutions. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Halo Service Solutions. |
| [View Tickets](actions/view-tickets.md) | read | Retrieves tickets from a Halo Service Solutions ticket view. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Halo Service Solutions. |
| [Create User](actions/create-user.md) | create | Creates a new user in Halo Service Solutions. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Halo Service Solutions. |
| [Get Current Agent](actions/get-current-agent.md) | read | Retrieves the current agent from Halo Service Solutions. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Halo Service Solutions. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from Halo Service Solutions. |
| [List Users](actions/list-users.md) | read | Retrieves users from Halo Service Solutions. |

