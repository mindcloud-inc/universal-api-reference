# <img src="https://images.mindcloud.co/apps/icons/contact-drive_1774886199140.png" alt="ContactDrive logo" width="28" height="28"> ContactDrive: Universal API

Manage contacts, segment audiences, and track relationships in ContactDrive

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contactDrive/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.contactdrive.io
- **Vendor API docs:** https://help.contactdrive.io/article/16-api-v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactDrive/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Contact](actions/create-or-update-contact.md) | update |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Retrieve Contact](actions/retrieve-contact.md) | read |  |

