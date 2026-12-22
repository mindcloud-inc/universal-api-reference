# <img src="https://images.mindcloud.co/apps/icons/microsoft365people_1776176076465.png" alt="Microsoft 365 People logo" width="28" height="28"> Microsoft 365 People: Universal API

Work with Microsoft 365 people and Outlook contacts through Microsoft Graph.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365People/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft365.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365People/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Microsoft 365 People. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Microsoft 365 People. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Microsoft 365 People. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Microsoft 365 People. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Microsoft 365 People. |

### People

| Action | Operation | Description |
| --- | --- | --- |
| [List People](actions/list-people.md) | read | Retrieves relevant people from Microsoft 365 People. |

