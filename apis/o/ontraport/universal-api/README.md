# <img src="https://images.mindcloud.co/apps/icons/ontraport_1773241701143.png" alt="Ontraport logo" width="28" height="28"> Ontraport: Universal API

Manage contacts, campaigns, payments, and messaging in Ontraport

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ontraport/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ontraport.com/
- **Vendor API docs:** https://api.ontraport.com/doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Contact Object Meta](actions/retrieve-contact-object-meta.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-contact-object-meta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Ontraport. |
| [Retrieve Contact Collection Info](actions/retrieve-contact-collection-info.md) | read | Retrieves collection info for contacts in Ontraport. |
| [Retrieve Contact Object Meta](actions/retrieve-contact-object-meta.md) | read | Retrieves metadata for contact objects in Ontraport. |
| [Retrieve Specific Contact](actions/retrieve-specific-contact.md) | read | Retrieves a specific contact from Ontraport. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves a list of messages from Ontraport. |
| [Retrieve Message Collection Info](actions/retrieve-message-collection-info.md) | read | Retrieves collection info for messages in Ontraport. |
| [Retrieve Message Meta](actions/retrieve-message-meta.md) | read | Retrieves metadata for messages in Ontraport. |
| [Retrieve Specific Message](actions/retrieve-specific-message.md) | read | Retrieves a specific message from Ontraport. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Ontraport. |
| [Retrieve Product Collection Info](actions/retrieve-product-collection-info.md) | read | Retrieves collection info for products in Ontraport. |
| [Retrieve Product Object Meta](actions/retrieve-product-object-meta.md) | read | Retrieves metadata for product objects in Ontraport. |
| [Retrieve Specific Product](actions/retrieve-specific-product.md) | read | Retrieves a specific product from Ontraport. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from Ontraport. |
| [Retrieve Specific Tag](actions/retrieve-specific-tag.md) | read | Retrieves a specific tag from Ontraport. |
| [Retrieve Tag Collection Info](actions/retrieve-tag-collection-info.md) | read | Retrieves collection info for tags in Ontraport. |
| [Retrieve Tag Object Meta](actions/retrieve-tag-object-meta.md) | read | Retrieves metadata for tag objects in Ontraport. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Ontraport. |
| [Retrieve Specific Task](actions/retrieve-specific-task.md) | read | Retrieves a specific task from Ontraport. |
| [Retrieve Task Collection Info](actions/retrieve-task-collection-info.md) | read | Retrieves collection info for tasks in Ontraport. |
| [Retrieve Task Object Meta](actions/retrieve-task-object-meta.md) | read | Retrieves metadata for task objects in Ontraport. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves a list of transactions from Ontraport. |
| [Retrieve Single Transaction](actions/retrieve-single-transaction.md) | read | Retrieves a single transaction from Ontraport. |
| [Retrieve Transaction Collection Info](actions/retrieve-transaction-collection-info.md) | read | Retrieves collection info for transactions in Ontraport. |
| [Retrieve Transaction Object Meta](actions/retrieve-transaction-object-meta.md) | read | Retrieves metadata for transaction objects in Ontraport. |

