# <img src="https://images.mindcloud.co/apps/icons/whautomate_1775054468482.png" alt="Whautomate logo" width="28" height="28"> Whautomate: Universal API

Manage contacts, messages, broadcasts, appointments, and WhatsApp automations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whautomate/latest
- **Category:** Support / Contact Center
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whautomate.com
- **Vendor API docs:** https://help.whautomate.com/product-guides/whautomate-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (21)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account information from Whautomate. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Whautomate. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Whautomate. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Whautomate. |
| [Search Contacts](actions/search-contacts.md) | read | Finds matching contacts in Whautomate. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Whautomate. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client](actions/add-client.md) | create | Creates a new client in Whautomate. |
| [Add Tags to Client](actions/add-tags-to-client.md) | update | Updates an existing client in Whautomate by adding tags. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Whautomate. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Whautomate. |
| [Remove Tags from Client](actions/remove-tags-from-client.md) | update | Updates an existing client in Whautomate by removing tags. |
| [Search Clients](actions/search-clients.md) | read | Finds matching clients in Whautomate. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Whautomate. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Staff](actions/get-staff.md) | read | Retrieves a staff member from Whautomate. |
| [List Staffs](actions/list-staffs.md) | read | Retrieves staff members from Whautomate. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Whautomate. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location from Whautomate. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client Tag](actions/add-client-tag.md) | create | Creates a new client tag in Whautomate. |
| [Delete Client Tag](actions/delete-client-tag.md) | delete | Deletes an existing client tag from Whautomate. |
| [Get Client Tag](actions/get-client-tag.md) | read | Retrieves a client tag from Whautomate. |
| [List Client Tags](actions/list-client-tags.md) | read | Retrieves client tags from Whautomate. |

