# <img src="https://images.mindcloud.co/apps/icons/images-11_1774543500188.png" alt="Pipeliner Cloud logo" width="28" height="28"> Pipeliner Cloud: Universal API

Pipeliner Cloud is a CRM platform for managing accounts, contacts, opportunities, leads, activities, products, and related sales data through the Pipeliner Cloud REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pipelinerCloud/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pipelinersales.com/
- **Vendor API docs:** https://pipelinercrm.eu.apidog.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelinerCloud/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Pipeliner Cloud. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing account from Pipeliner Cloud. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Pipeliner Cloud. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Pipeliner Cloud. |
| [Merge Accounts](actions/merge-accounts.md) | update | Merges existing accounts in Pipeliner Cloud. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Pipeliner Cloud. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Pipeliner Cloud. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Pipeliner Cloud. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Pipeliner Cloud. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Pipeliner Cloud. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Pipeliner Cloud. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Pipeliner Cloud. |
| [Merge Contacts](actions/merge-contacts.md) | update | Merges existing contacts in Pipeliner Cloud. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Pipeliner Cloud. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Pipeliner Cloud. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Pipeliner Cloud. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Pipeliner Cloud. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Pipeliner Cloud. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Pipeliner Cloud. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in Pipeliner Cloud. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an existing opportunity from Pipeliner Cloud. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from Pipeliner Cloud. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from Pipeliner Cloud. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in Pipeliner Cloud. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Upsert Products](actions/batch-upsert-products.md) | update | Creates or updates products in Pipeliner Cloud in batches. |
| [Create Product](actions/create-product.md) | create | Creates a new product in Pipeliner Cloud. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Pipeliner Cloud. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Pipeliner Cloud. |
| [List Products](actions/list-products.md) | read | Retrieves products from Pipeliner Cloud. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Pipeliner Cloud. |

