# <img src="https://images.mindcloud.co/apps/icons/swipe-one_1774288224822.png" alt="Swipe One logo" width="28" height="28"> Swipe One: Universal API

Manage contacts, automate marketing, and track sales pipelines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/swipeOne/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.swipeone.com
- **Vendor API docs:** https://docs.swipeone.com/en/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact Fields](actions/get-contact-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swipeOne/actions/get-contact-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Zapier Contact](actions/create-zapier-contact.md) | create |  |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Fields](actions/get-contact-fields.md) | read |  |

### Contact Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Property](actions/create-contact-property.md) | create |  |
| [Get Contact Property](actions/get-contact-property.md) | read |  |
| [List Contact Properties](actions/list-contact-properties.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Segment Contacts](actions/list-segment-contacts.md) | read |  |
| [List Tag Contacts](actions/list-tag-contacts.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Update Contact Tags](actions/update-contact-tags.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Zapier Event](actions/create-zapier-event.md) | create |  |
| [List Make Events](actions/list-make-events.md) | read |  |
| [List Zapier Events](actions/list-zapier-events.md) | read |  |

### Event Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Definition](actions/create-event-definition.md) | create |  |

### Event Property

| Action | Operation | Description |
| --- | --- | --- |
| [Get Make Event Properties](actions/get-make-event-properties.md) | read |  |
| [Get Zapier Event Properties](actions/get-zapier-event-properties.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [List Contact Events](actions/list-contact-events.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Contact Notes](actions/list-contact-notes.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create |  |
| [Get Segment](actions/get-segment.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Contact Tasks](actions/list-contact-tasks.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

