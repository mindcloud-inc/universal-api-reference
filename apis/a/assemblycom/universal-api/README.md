# <img src="https://images.mindcloud.co/apps/icons/idd0iz-pu1f-1773776828251_1773776835773.png" alt="Assembly.com logo" width="28" height="28"> Assembly.com: Universal API

Manage clients, tasks, contracts, invoices, and messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assemblycom/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assembly.com
- **Vendor API docs:** https://docs.assembly.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List App Installs](actions/list-app-installs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-app-installs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### App Install

| Action | Operation | Description |
| --- | --- | --- |
| [List App Installs](actions/list-app-installs.md) | read | Retrieves app installs in the current Assembly.com workspace. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Assembly.com. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Assembly.com. |
| [Retrieve Client](actions/retrieve-client.md) | read | Retrieves a client from Assembly.com by ID. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Assembly.com. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Assembly.com. |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves a company from Assembly.com by ID. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Assembly.com. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from Assembly.com. |
| [Retrieve Contract](actions/retrieve-contract.md) | read | Retrieves a contract from Assembly.com by ID. |
| [Send Contract](actions/send-contract.md) | create | Sends a contract in Assembly.com. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in Assembly.com. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Assembly.com. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from Assembly.com by ID. |

### Message Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message Channel](actions/create-message-channel.md) | create | Creates a message channel in Assembly.com. |
| [List Message Channels](actions/list-message-channels.md) | read | Retrieves message channels from Assembly.com. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from an Assembly.com message channel. |
| [Send Message](actions/send-message.md) | create | Sends a message in an Assembly.com message channel. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a note in Assembly.com. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Assembly.com. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Assembly.com. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an existing subscription in Assembly.com. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in Assembly.com. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Assembly.com. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Assembly.com. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Assembly.com. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from Assembly.com by ID. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Assembly.com. |

