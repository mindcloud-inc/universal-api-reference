# <img src="https://images.mindcloud.co/apps/icons/ecotrak_1773159935687.png" alt="Ecotrak logo" width="28" height="28"> Ecotrak: Universal API

Manage assets, work orders, invoices, and locations in Ecotrak.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ecotrak/latest
- **Category:** Support / Field Service
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ecotrak.com
- **Vendor API docs:** https://api-docs.ecotrak.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecotrak/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

## Actions (8)

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Search Invoices](actions/search-invoices.md) | read | Finds invoices in Ecotrak by approved or created date. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Ecotrak. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Ecotrak. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Ecotrak. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Ecotrak. |
| [Update User Assigned Locations](actions/update-user-assigned-locations.md) | update | Updates a user's assigned locations in Ecotrak. |

### Work Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves work orders updated today from Ecotrak. |
| [Search Work Orders](actions/search-work-orders.md) | read | Finds work orders in Ecotrak by status or updated date. |

