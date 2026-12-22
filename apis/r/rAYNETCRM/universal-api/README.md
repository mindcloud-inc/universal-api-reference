# <img src="https://images.mindcloud.co/apps/icons/r-aynetcrm_1774631817697.png" alt="RAYNET CRM logo" width="28" height="28"> RAYNET CRM: Universal API

RAYNET CRM is a cloud CRM for managing accounts, contacts, leads, deals, products, projects, activities, documents, and related sales workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rAYNETCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://raynetcrm.com/
- **Vendor API docs:** https://app.raynetcrm.com/api/doc/index-en.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Delete Company](actions/delete-company.md) | delete |  |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create |  |
| [Delete Deal](actions/delete-deal.md) | delete |  |
| [Get Deal](actions/get-deal.md) | read |  |
| [List Deals](actions/list-deals.md) | read |  |
| [Update Deal](actions/update-deal.md) | update |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Lead](actions/convert-lead.md) | update |  |
| [Create Lead](actions/create-lead.md) | create |  |
| [Delete Lead](actions/delete-lead.md) | delete |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Lead](actions/update-lead.md) | update |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

