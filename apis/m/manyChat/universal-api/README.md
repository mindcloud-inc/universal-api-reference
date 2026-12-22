# <img src="https://images.mindcloud.co/apps/icons/idh-hq-zx-le5-logos_1773161920130.png" alt="ManyChat logo" width="28" height="28"> ManyChat: Universal API

Manage subscribers, tags, fields, and messaging flows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/manyChat/latest
- **Category:** Marketing
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://manychat.com
- **Vendor API docs:** https://api.manychat.com/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Page Info](actions/get-page-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/get-page-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Bot Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Field](actions/create-bot-field.md) | create | Creates a new bot field in ManyChat. |
| [List Bot Fields](actions/list-bot-fields.md) | read | Retrieves page bot fields from ManyChat. |
| [Set Bot Field](actions/set-bot-field.md) | update | Updates an existing bot field in ManyChat. |
| [Set Bot Fields](actions/set-bot-fields.md) | update | Updates multiple bot fields in ManyChat. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in ManyChat. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves page custom fields from ManyChat. |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Flows](actions/list-flows.md) | read | Retrieves page flows from ManyChat. |

### Growth Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List Growth Tools](actions/list-growth-tools.md) | read | Retrieves growth tools from ManyChat. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Content](actions/send-content.md) | create | Sends content to a subscriber in ManyChat. |
| [Send Flow](actions/send-flow.md) | create | Sends an automation flow in ManyChat. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Info](actions/get-page-info.md) | read | Retrieves connected page details from ManyChat. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Subscriber](actions/add-tag-to-subscriber.md) | update | Adds a tag to a subscriber in ManyChat. |
| [Add Tag To Subscriber By Name](actions/add-tag-to-subscriber-by-name.md) | update | Adds a tag to a subscriber in ManyChat by name. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in ManyChat. |
| [Get Subscriber Info](actions/get-subscriber-info.md) | read | Retrieves a subscriber from ManyChat. |
| [Get Subscriber Info By User Ref](actions/get-subscriber-info-by-user-ref.md) | read | Finds a subscriber in ManyChat by user ref. |
| [Remove Tag From Subscriber](actions/remove-tag-from-subscriber.md) | update | Removes a tag from a subscriber in ManyChat. |
| [Remove Tag From Subscriber By Name](actions/remove-tag-from-subscriber-by-name.md) | update | Removes a tag from a subscriber in ManyChat by name. |
| [Search Subscribers by Custom Field](actions/search-subscribers-by-custom-field.md) | read | Finds subscribers in ManyChat by custom field. |
| [Search Subscribers by Name](actions/search-subscribers-by-name.md) | read | Finds subscribers in ManyChat by name. |
| [Search Subscribers by System Field](actions/search-subscribers-by-system-field.md) | read | Finds subscribers in ManyChat by system field. |
| [Set Subscriber Custom Field](actions/set-subscriber-custom-field.md) | update | Updates a subscriber custom field in ManyChat. |
| [Set Subscriber Custom Field By Name](actions/set-subscriber-custom-field-by-name.md) | update | Updates a subscriber custom field in ManyChat by name. |
| [Set Subscriber Custom Fields](actions/set-subscriber-custom-fields.md) | update | Updates subscriber custom fields in ManyChat. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in ManyChat. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in ManyChat. |
| [List Tags](actions/list-tags.md) | read | Retrieves available page tags from ManyChat. |
| [Remove Tag](actions/remove-tag.md) | delete | Deletes an existing tag from ManyChat. |

