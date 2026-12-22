# <img src="https://images.mindcloud.co/apps/icons/maildroppa-icon_1775765112663.png" alt="Maildroppa logo" width="28" height="28"> Maildroppa: Universal API

Official Maildroppa API (Beta) wrapper for subscribers, segments, tags, field types, and signup forms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/maildroppa/latest
- **Category:** Marketing
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://maildroppa.com
- **Vendor API docs:** https://api.maildroppa.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Subscribers](actions/count-subscribers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Field Matcher

| Action | Operation | Description |
| --- | --- | --- |
| [List Field Matchers](actions/list-field-matchers.md) | read |  |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create |  |
| [Delete Segment](actions/delete-segment.md) | delete |  |
| [Get Segment](actions/get-segment.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |
| [Update Segment](actions/update-segment.md) | update |  |

### Signup Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Signup Forms](actions/list-signup-forms.md) | read | Retrieves signup form overviews from Maildroppa. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Count Filtered Subscribers](actions/count-filtered-subscribers.md) | read | Counts Maildroppa subscribers by segment expression. |
| [Count Subscribers](actions/count-subscribers.md) | read | Counts Maildroppa subscribers by status. |
| [Create Double Opt-In Subscriber](actions/create-double-opt-in-subscriber.md) | create | Starts double opt-in for a new Maildroppa subscriber. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Maildroppa without double opt-in. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes a subscriber from Maildroppa by ID. |
| [Delete Subscriber By Email](actions/delete-subscriber-by-email.md) | delete | Deletes a subscriber from Maildroppa by email address. |
| [Delete Subscriber Field By Email](actions/delete-subscriber-field-by-email.md) | delete |  |
| [Delete Subscriber Field By ID](actions/delete-subscriber-field-by-id.md) | delete |  |
| [Delete Subscribers](actions/delete-subscribers.md) | delete | Deletes multiple subscribers from Maildroppa by ID. |
| [Delete Subscribers By Status](actions/delete-subscribers-by-status.md) | delete | Deletes all Maildroppa subscribers for a selected status. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Maildroppa by ID. |
| [List Filtered Subscribers](actions/list-filtered-subscribers.md) | read | Finds Maildroppa subscribers by segment expression. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from Maildroppa with pagination. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates a subscriber in Maildroppa without changing the email. |
| [Update Subscriber Email](actions/update-subscriber-email.md) | update | Updates a subscriber email address in Maildroppa. |
| [Upsert Subscriber Field By Email](actions/upsert-subscriber-field-by-email.md) | update |  |
| [Upsert Subscriber Field By ID](actions/upsert-subscriber-field-by-id.md) | update |  |

### Subscriber Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber Field](actions/create-subscriber-field.md) | create |  |
| [Delete Subscriber Field](actions/delete-subscriber-field.md) | delete |  |
| [List Subscriber Fields](actions/list-subscriber-fields.md) | read |  |
| [Update Subscriber Field](actions/update-subscriber-field.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Tag By Email](actions/add-subscriber-tag-by-email.md) | update |  |
| [Add Subscriber Tag By ID](actions/add-subscriber-tag-by-id.md) | update |  |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Subscriber Tag By Email](actions/delete-subscriber-tag-by-email.md) | delete |  |
| [Delete Subscriber Tag By ID](actions/delete-subscriber-tag-by-id.md) | delete |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

