# <img src="https://images.mindcloud.co/apps/icons/previsto_1774973389259.png" alt="Previsto logo" width="28" height="28"> Previsto: Universal API

Manage contacts, assignments, service agreements, and account data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/previsto/latest
- **Category:** Support / Field Service
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://previsto.com
- **Vendor API docs:** https://developer.previsto.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/previsto/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Previsto. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Previsto. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Previsto. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Previsto. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Previsto. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Previsto. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Previsto. |
| [Retrieve Organization](actions/retrieve-organization.md) | read | Retrieves an organization from Previsto. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Previsto. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Agreement](actions/create-service-agreement.md) | create | Creates a new service agreement in Previsto. |
| [Delete Service Agreement](actions/delete-service-agreement.md) | delete | Deletes an existing service agreement from Previsto. |
| [Retrieve Service Agreement](actions/retrieve-service-agreement.md) | read | Retrieves a service agreement from Previsto. |
| [Update Service Agreement](actions/update-service-agreement.md) | update | Updates an existing service agreement in Previsto. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Agreements](actions/list-service-agreements.md) | read | Retrieves service agreements from Previsto. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assignment](actions/create-assignment.md) | create | Creates a new assignment in Previsto. |
| [Delete Assignment](actions/delete-assignment.md) | delete | Deletes an existing assignment from Previsto. |
| [List Assignments](actions/list-assignments.md) | read | Retrieves assignments from Previsto. |
| [Retrieve Assignment](actions/retrieve-assignment.md) | read | Retrieves an assignment from Previsto. |
| [Update Assignment](actions/update-assignment.md) | update | Updates an existing assignment in Previsto. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from Previsto. |

