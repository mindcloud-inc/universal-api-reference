# <img src="https://images.mindcloud.co/apps/icons/cogmentocrm-2482-logo-1596779297-4mlxv_1778085721067.png" alt="Cogmento CRM logo" width="28" height="28"> Cogmento CRM: Universal API

Cogmento CRM is a customer relationship management platform for managing contacts, deals, tasks, products, and account templates through the Cogmento API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cogmentoCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cogmento.com/
- **Vendor API docs:** https://docs.cogmento.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cogmentoCRM/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create |  |
| [List Deals](actions/list-deals.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

