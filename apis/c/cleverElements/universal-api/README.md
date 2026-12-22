# <img src="https://images.mindcloud.co/apps/icons/clever-elements_1775239441212.png" alt="Clever Elements logo" width="28" height="28"> Clever Elements: Universal API

SOAP API wrapper for Clever Elements mailing lists, subscribers, newsletters, and custom subscriber fields.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cleverElements/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cleverelements.com/
- **Vendor API docs:** https://docs.cleverelements.com/kb/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cleverElements/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Field](actions/add-subscriber-field.md) | create |  |
| [Delete Subscriber Field](actions/delete-subscriber-field.md) | delete |  |
| [List Subscriber Fields](actions/list-subscriber-fields.md) | read |  |

### Email Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber History](actions/get-subscriber-history.md) | read |  |
| [List Sent Newsletters](actions/list-sent-newsletters.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add List](actions/add-list.md) | create |  |
| [Delete List](actions/delete-list.md) | delete |  |
| [Get List Details](actions/get-list-details.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create |  |
| [Add Subscriber DOI](actions/add-subscriber-doi.md) | create |  |
| [Delete Subscriber](actions/delete-subscriber.md) | delete |  |
| [Get Subscriber By Email](actions/get-subscriber-by-email.md) | read |  |
| [List Newsletter Receivers](actions/list-newsletter-receivers.md) | read |  |
| [List Subscriber Details](actions/list-subscriber-details.md) | read |  |
| [List Subscribers](actions/list-subscribers.md) | read |  |
| [List Unsubscribed Subscribers](actions/list-unsubscribed-subscribers.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriber Subscriptions](actions/list-subscriber-subscriptions.md) | read |  |
| [Unsubscribe Subscriber From All Lists](actions/unsubscribe-subscriber-from-all-lists.md) | delete |  |
| [Unsubscribe Subscriber From List](actions/unsubscribe-subscriber-from-list.md) | delete |  |

