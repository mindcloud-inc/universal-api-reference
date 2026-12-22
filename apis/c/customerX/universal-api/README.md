# <img src="https://images.mindcloud.co/apps/icons/customer-x_1775057612260.png" alt="CustomerX logo" width="28" height="28"> CustomerX: Universal API

Manage customers, contracts, tickets, tasks, and financial records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/customerX/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://customerx.cx/
- **Vendor API docs:** https://doc.api.customerx.com.br/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerX/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in CustomerX. |
| [Create Or Update Contact](actions/create-or-update-contact.md) | update | Creates or updates a contact in CustomerX. |
| [Delete Contact By External ID](actions/delete-contact-by-external-id.md) | delete | Deletes an existing contact from CustomerX by external ID. |
| [Find Contact](actions/find-contact.md) | read | Finds a contact in CustomerX by search filters. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from CustomerX. |
| [Update Contact By External ID](actions/update-contact-by-external-id.md) | update | Updates an existing contact in CustomerX by external ID. |

### Contract Additive

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Additive](actions/create-contract-additive.md) | create | Creates a new contract additive in CustomerX. |
| [Get Contract Additive](actions/get-contract-additive.md) | read | Retrieves contract additive details from CustomerX. |
| [List Contract Additives](actions/list-contract-additives.md) | read | Retrieves a list of contract additives from CustomerX. |
| [Update Contract Additive By External ID](actions/update-contract-additive-by-external-id.md) | update | Updates an existing contract additive in CustomerX by external ID. |

### Contract Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Plan](actions/create-contract-plan.md) | create | Creates a new contract plan in CustomerX. |
| [Get Contract Plan](actions/get-contract-plan.md) | read | Retrieves contract plan details from CustomerX. |
| [List Contract Plans](actions/list-contract-plans.md) | read | Retrieves a list of contract plans from CustomerX. |
| [Update Contract Plan By External ID](actions/update-contract-plan-by-external-id.md) | update | Updates an existing contract plan in CustomerX by external ID. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Contract](actions/cancel-contract.md) | update | Cancels an existing contract in CustomerX. |
| [Create Contract](actions/create-contract.md) | create | Creates a new contract in CustomerX. |
| [Delete Contract By External ID](actions/delete-contract-by-external-id.md) | delete | Deletes an existing contract from CustomerX by external ID. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves a list of contracts from CustomerX. |
| [Reactivate Contract By External ID](actions/reactivate-contract-by-external-id.md) | update | Reactivates an existing contract in CustomerX by external ID. |
| [Update Contract By External ID](actions/update-contract-by-external-id.md) | update | Updates an existing contract in CustomerX by external ID. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in CustomerX. |
| [Create Or Update Customer](actions/create-or-update-customer.md) | update | Creates or updates a customer in CustomerX. |
| [Delete Customer By External ID](actions/delete-customer-by-external-id.md) | delete | Deletes an existing customer from CustomerX by external ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from CustomerX. |
| [Reactivate Customer By External ID](actions/reactivate-customer-by-external-id.md) | update | Reactivates an existing customer in CustomerX by external ID. |
| [Update Customer By External ID](actions/update-customer-by-external-id.md) | update | Updates an existing customer in CustomerX by external ID. |

### Financial

| Action | Operation | Description |
| --- | --- | --- |
| [Create Financial](actions/create-financial.md) | create | Creates a new financial record in CustomerX. |
| [Delete Financial By External ID](actions/delete-financial-by-external-id.md) | delete | Deletes an existing financial record from CustomerX by external ID. |
| [List Financials](actions/list-financials.md) | read | Retrieves a list of financial records from CustomerX. |
| [Update Financial By External ID](actions/update-financial-by-external-id.md) | update | Updates an existing financial record in CustomerX by external ID. |

### Journeys

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer Journey](actions/add-customer-journey.md) | create | Creates a customer journey link in CustomerX. |
| [List Customer Journeys](actions/list-customer-journeys.md) | read | Retrieves linked customer journeys from CustomerX. |
| [Remove Customer Journey](actions/remove-customer-journey.md) | delete | Deletes a customer journey link from CustomerX. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in CustomerX. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from CustomerX. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in CustomerX. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Ticket](actions/create-or-update-ticket.md) | update | Creates or updates a ticket in CustomerX. |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in CustomerX. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from CustomerX. |
| [Update Ticket By External ID](actions/update-ticket-by-external-id.md) | update | Updates an existing ticket in CustomerX by external ID. |

