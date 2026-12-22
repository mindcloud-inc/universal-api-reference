# <img src="https://images.mindcloud.co/apps/icons/happy-sms-icon-square_1775574122521.png" alt="Happy SMS logo" width="28" height="28"> Happy SMS: Universal API

Happy SMS lets you send SMS messages, inspect delivery status, manage custom-data documents, and read account balances through the official Happy SMS REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/happySMS/latest
- **Category:** Communication / Team Messaging
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sms.happy.nc
- **Vendor API docs:** https://www.happy.nc/docs/sms.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Create Documents Batch](actions/create-documents-batch.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Delete Documents Batch](actions/delete-documents-batch.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Update Document](actions/update-document.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create |  |
| [Create Messages Batch](actions/create-messages-batch.md) | create |  |
| [Delete Message](actions/delete-message.md) | delete |  |
| [Delete Messages Batch](actions/delete-messages-batch.md) | delete |  |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |
| [Pop Messages](actions/pop-messages.md) | read |  |
| [Search Messages](actions/search-messages.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read |  |

