# <img src="https://images.mindcloud.co/apps/icons/favicon_1774986524083.png" alt="Uku logo" width="28" height="28"> Uku: Universal API

Manage clients, tasks, time entries, contracts, and invoices with Uku

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uku/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getuku.com/
- **Vendor API docs:** https://app.getuku.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uku/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Uku. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from Uku. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Field](actions/get-client-field.md) | read | Retrieves a client field from Uku. |
| [List Client Fields](actions/list-client-fields.md) | read | Retrieves client fields from Uku. |
| [List Product Fields](actions/list-product-fields.md) | read | Retrieves product fields from Uku. |
| [List Task Fields](actions/list-task-fields.md) | read | Retrieves task fields from Uku. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Uku. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Uku. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Uku. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice Seller](actions/get-invoice-seller.md) | read | Retrieves an invoice seller from Uku. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from Uku. |
| [List Invoice Sellers](actions/list-invoice-sellers.md) | read | Retrieves invoice sellers from Uku. |
| [List Members](actions/list-members.md) | read | Retrieves members from Uku. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Group](actions/get-client-group.md) | read | Retrieves a client group from Uku. |
| [Get Member Group](actions/get-member-group.md) | read | Retrieves a member group from Uku. |
| [List Client Groups](actions/list-client-groups.md) | read | Retrieves client groups from Uku. |
| [List Member Groups](actions/list-member-groups.md) | read | Retrieves member groups from Uku. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Uku. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic](actions/get-topic.md) | read | Retrieves a topic from Uku. |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from Uku. |

