# <img src="https://images.mindcloud.co/apps/icons/smartr-mail_1774361339833.png" alt="SmartrMail logo" width="28" height="28"> SmartrMail: Universal API

Manage subscriber lists and subscribers in SmartrMail

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartrMail/latest
- **Category:** Marketing
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smartrmail.com
- **Vendor API docs:** https://docs.smartrmail.com/en/collections/30284-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subscriber Lists](actions/list-subscriber-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/list-subscriber-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscribers to List](actions/add-subscribers-to-list.md) | create | Adds subscribers to a specific SmartrMail list. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from SmartrMail by identifier. |
| [List Subscribers in List](actions/list-subscribers-in-list.md) | read | Retrieves subscribers from a specific SmartrMail list. |
| [Remove Subscriber From List](actions/remove-subscriber-from-list.md) | delete | Removes a subscriber from a specific SmartrMail list. |
| [Resubscribe Subscriber](actions/resubscribe-subscriber.md) | update | Resubscribes a subscriber in SmartrMail by identifier. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes a subscriber in SmartrMail by identifier. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in SmartrMail. |

### Subscriber List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber List](actions/create-subscriber-list.md) | create | Creates a new subscriber list in SmartrMail. |
| [Delete Subscriber List](actions/delete-subscriber-list.md) | delete | Deletes an existing subscriber list from SmartrMail. |
| [Get Subscriber List](actions/get-subscriber-list.md) | read | Retrieves a subscriber list from SmartrMail. |
| [List Subscriber Lists](actions/list-subscriber-lists.md) | read | Retrieves subscriber lists from your SmartrMail account. |
| [Update Subscriber List](actions/update-subscriber-list.md) | update | Updates an existing subscriber list in SmartrMail. |

