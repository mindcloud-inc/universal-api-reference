# <img src="https://images.mindcloud.co/apps/icons/agendor_1773932328033.png" alt="Agendor logo" width="28" height="28"> Agendor: Universal API

Agendor CRM API integration for people, organizations, deals, and account actions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agendor/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agendor.com.br
- **Vendor API docs:** https://api.agendor.com.br/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agendor/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Agendor. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an existing organization from Agendor. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Agendor by ID. |
| [List Organizations](actions/list-organizations.md) | read | Finds organizations in Agendor by search filters. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Agendor. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Agendor. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from Agendor. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Agendor by ID. |
| [List People](actions/list-people.md) | read | Finds people in Agendor by search filters. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Agendor. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal For Organization](actions/create-deal-for-organization.md) | create | Creates a new deal for an organization in Agendor. |
| [Create Deal For Person](actions/create-deal-for-person.md) | create | Creates a new deal for a person in Agendor. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Agendor. |

