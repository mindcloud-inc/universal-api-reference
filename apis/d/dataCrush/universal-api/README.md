# <img src="https://images.mindcloud.co/apps/icons/clip-path-group_1781650135983.png" alt="DataCrush logo" width="28" height="28"> DataCrush: Universal API

DataCrush is a CRM and marketing automation platform with REST API endpoints for contacts, accounts, opportunities, and ecommerce entities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataCrush/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datacrush.la/
- **Vendor API docs:** https://help.datacrush.la/hc/es-419/categories/360004031271-Base-de-Conocimientos

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Contacts](actions/search-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataCrush/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

## Actions (30)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ecommerce Category](actions/create-ecommerce-category.md) | create | Creates an ecommerce category in DataCrush. |
| [Update Ecommerce Category](actions/update-ecommerce-category.md) | update | Updates an ecommerce category in DataCrush. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Search Contacts By Lifecycle](actions/change-contact-email.md) | read | Finds contacts in DataCrush by lifecycle. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in DataCrush. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from DataCrush. |
| [Search Contacts By Email](actions/import-contacts.md) | read | Finds contacts in DataCrush by email address. |
| [Search Contacts By Contact Key](actions/ingest-contact-event.md) | read | Finds contacts in DataCrush by contact key. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in DataCrush by email address. |
| [Search Contacts In List](actions/search-contacts-in-list.md) | read | Finds contacts in DataCrush by list ID. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in DataCrush. |

### CRM Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Account](actions/add-contact-to-account.md) | update | Adds a contact to an account in DataCrush. |
| [Create Account](actions/create-account.md) | create | Creates a new account in DataCrush. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing account from DataCrush. |
| [Search Accounts By Domain](actions/import-contacts-to-existing-list.md) | read | Finds accounts in DataCrush by domain. |
| [Remove Contact From Account](actions/remove-contact-from-account.md) | update | Removes a contact from an account in DataCrush. |
| [Search Accounts](actions/search-accounts.md) | read | Finds accounts in DataCrush by name. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in DataCrush. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ecommerce Customer](actions/create-ecommerce-customer.md) | create | Creates an ecommerce customer in DataCrush. |
| [Update Ecommerce Customer](actions/update-ecommerce-customer.md) | update | Updates an ecommerce customer in DataCrush. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Opportunity](actions/add-contact-to-opportunity.md) | update | Adds a contact to an opportunity in DataCrush. |
| [Change Opportunity Stage](actions/change-opportunity-stage.md) | update | Updates an opportunity stage in DataCrush. |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in DataCrush. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an existing opportunity from DataCrush. |
| [Remove Contact From Opportunity](actions/remove-contact-from-opportunity.md) | update | Removes a contact from an opportunity in DataCrush. |
| [Search Opportunities](actions/search-opportunities.md) | read | Finds opportunities in DataCrush by name. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in DataCrush. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ecommerce Order](actions/create-ecommerce-order.md) | create | Creates an ecommerce order in DataCrush. |
| [Update Ecommerce Order](actions/update-ecommerce-order.md) | update | Updates an ecommerce order in DataCrush. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ecommerce Product](actions/create-ecommerce-product.md) | create | Creates an ecommerce product in DataCrush. |
| [Update Ecommerce Product](actions/update-ecommerce-product.md) | update | Updates an ecommerce product in DataCrush. |

