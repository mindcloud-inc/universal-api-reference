# <img src="https://images.mindcloud.co/apps/icons/kit_1772206549090.png" alt="Kit logo" width="28" height="28"> Kit: Universal API

Kit, formerly ConvertKit, is an email marketing platform for creators to manage subscribers, tags, forms, sequences, broadcasts, and audience growth automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kit/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kit.com
- **Vendor API docs:** https://developers.kit.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Broadcast](actions/get-broadcast.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kit/actions/get-broadcast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves current account details from Kit. |

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Create Broadcast](actions/create-broadcast.md) | create | Creates a new broadcast in Kit. |
| [Get Broadcast](actions/get-broadcast.md) | read | Retrieves a broadcast record from Kit. |
| [List Broadcasts](actions/list-broadcasts.md) | read | Lists broadcasts in your Kit account. |
| [Update Broadcast](actions/update-broadcast.md) | update | Updates an existing broadcast in Kit. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Kit. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Lists custom fields in your Kit account. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Lists forms in your Kit account. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Lists segments in your Kit account. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [List Sequences](actions/list-sequences.md) | read | Lists sequences in your Kit account. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber to Form](actions/add-subscriber-to-form.md) | create | Adds an existing subscriber to a Kit form. |
| [Add Subscriber to Sequence](actions/add-subscriber-to-sequence.md) | create | Adds an existing subscriber to a Kit sequence. |
| [Add Tag to Subscriber](actions/add-tag-to-subscriber.md) | update | Adds a tag to a Kit subscriber. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Kit. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber record from Kit. |
| [List Form Subscribers](actions/list-form-subscribers.md) | read | Lists subscribers for a Kit form. |
| [List Sequence Subscribers](actions/list-sequence-subscribers.md) | read | Lists subscribers for a Kit sequence. |
| [List Subscribers](actions/list-subscribers.md) | read | Lists subscribers in your Kit account. |
| [Remove Tag From Subscriber](actions/remove-tag-from-subscriber.md) | delete | Removes a tag from a Kit subscriber. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes an existing subscriber in Kit. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Kit. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Kit. |
| [List Tags](actions/list-tags.md) | read | Lists tags in your Kit account. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags for Subscriber](actions/list-tags-for-subscriber.md) | read | Lists tags for a Kit subscriber. |

