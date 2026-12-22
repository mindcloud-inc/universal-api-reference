# <img src="https://images.mindcloud.co/apps/icons/gorilla-desk_1773862395103.png" alt="GorillaDesk logo" width="28" height="28"> GorillaDesk: Universal API

Manage customers, users, and service data in GorillaDesk.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gorillaDesk/latest
- **Category:** Support / Field Service
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gorilladesk.com
- **Vendor API docs:** https://api.gorilladesk.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Company](actions/retrieve-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorillaDesk/actions/retrieve-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves company details from GorillaDesk. |

### Customer Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Note](actions/create-customer-note.md) | create | Creates a customer note in GorillaDesk. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in GorillaDesk. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from GorillaDesk. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from GorillaDesk. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in GorillaDesk. |

### Phone Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Types](actions/list-phone-types.md) | read | Retrieves phone types from GorillaDesk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from GorillaDesk. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from GorillaDesk. |

