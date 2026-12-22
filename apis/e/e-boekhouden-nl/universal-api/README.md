# <img src="https://images.mindcloud.co/apps/icons/0x0_1781889316082.png" alt="e-Boekhouden.nl logo" width="28" height="28"> e-Boekhouden.nl: Universal API

Dutch bookkeeping and accounting platform for invoices, relations, ledgers, and financial administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/e-boekhouden-nl/latest
- **Category:** Commerce / Accounting
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.e-boekhouden.nl/
- **Vendor API docs:** https://api.e-boekhouden.nl/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Relations](actions/list-relations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e-boekhouden-nl/actions/list-relations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Administrations

| Action | Operation | Description |
| --- | --- | --- |
| [List Administrations](actions/list-administrations.md) | read | Retrieves administrations from e-Boekhouden.nl. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Relations](actions/list-relations.md) | read | Retrieves relations from e-Boekhouden.nl. |

### Cost Center

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cost Center](actions/create-cost-center.md) | create | Creates a new cost center in e-Boekhouden.nl. |
| [Delete Cost Center](actions/delete-cost-center.md) | delete | Deletes a cost center from e-Boekhouden.nl. |
| [Get Cost Center](actions/get-cost-center.md) | read | Retrieves a cost center from e-Boekhouden.nl. |
| [Update Cost Center](actions/update-cost-center.md) | update | Updates a cost center in e-Boekhouden.nl. |

### Cost Centers

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Centers](actions/list-cost-centers.md) | read | Retrieves cost centers from e-Boekhouden.nl. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from e-Boekhouden.nl. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in e-Boekhouden.nl. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from e-Boekhouden.nl. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Templates](actions/list-invoice-templates.md) | read | Retrieves invoice templates from e-Boekhouden.nl. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from e-Boekhouden.nl. |

### Ledger

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ledger](actions/create-ledger.md) | create | Creates a new ledger in e-Boekhouden.nl. |
| [Get Ledger](actions/get-ledger.md) | read | Retrieves a ledger from e-Boekhouden.nl. |
| [Update Ledger](actions/update-ledger.md) | update | Updates a ledger in e-Boekhouden.nl. |

### Ledger Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ledger Balance](actions/get-ledger-balance.md) | read | Retrieves a ledger balance from e-Boekhouden.nl. |

### Ledgers

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledgers](actions/list-ledgers.md) | read | Retrieves ledgers from e-Boekhouden.nl. |

### Linked Administrations

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Administrations](actions/list-linked-administrations.md) | read | Retrieves linked administrations from e-Boekhouden.nl. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in e-Boekhouden.nl. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from e-Boekhouden.nl. |
| [Update Member](actions/update-member.md) | update | Updates a member in e-Boekhouden.nl. |

### Members

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves members from e-Boekhouden.nl for clubs or associations. |

### Mutation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mutation](actions/create-mutation.md) | create | Creates a new mutation in e-Boekhouden.nl. |
| [Get Mutation](actions/get-mutation.md) | read | Retrieves a mutation from e-Boekhouden.nl. |

### Mutations

| Action | Operation | Description |
| --- | --- | --- |
| [List Mutations](actions/list-mutations.md) | read | Retrieves mutations from e-Boekhouden.nl. |

### Outstanding Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Outstanding Invoices](actions/list-outstanding-invoices.md) | read | Retrieves outstanding invoices from e-Boekhouden.nl. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in e-Boekhouden.nl. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from e-Boekhouden.nl. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from e-Boekhouden.nl. |
| [Update Product](actions/update-product.md) | update | Updates a product in e-Boekhouden.nl. |

### Product Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Groups](actions/list-product-groups.md) | read | Retrieves product groups from e-Boekhouden.nl. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from e-Boekhouden.nl. |

### Relation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Relation](actions/create-relation.md) | create | Creates a new relation in e-Boekhouden.nl. |
| [Get Relation](actions/get-relation.md) | read | Retrieves a relation from e-Boekhouden.nl. |
| [Update Relation](actions/update-relation.md) | update | Updates a relation in e-Boekhouden.nl. |

### Units

| Action | Operation | Description |
| --- | --- | --- |
| [List Units](actions/list-units.md) | read | Retrieves units from e-Boekhouden.nl. |

