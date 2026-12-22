# <img src="https://images.mindcloud.co/apps/icons/bluefox-icon_1774895262684.png" alt="BlueFox Email logo" width="28" height="28"> BlueFox Email: Universal API

Send transactional, triggered, and campaign emails and manage contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blueFoxEmail/latest
- **Category:** Marketing
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bluefox.email
- **Vendor API docs:** https://bluefox.email/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subscribers](actions/list-subscribers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberListId": "string"
  }
}'
```

## Actions (14)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in BlueFox Email. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from BlueFox Email. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from BlueFox Email. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from BlueFox Email. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in BlueFox Email. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Email](actions/send-transactional-email.md) | create | Sends a transactional email through BlueFox Email. |
| [Send Triggered Email](actions/send-triggered-email.md) | create | Sends a triggered email through BlueFox Email. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Subscription](actions/activate-subscription.md) | update | Activates a subscriber in a BlueFox Email list. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from a BlueFox Email list. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from a BlueFox Email list. |
| [Pause Subscription](actions/pause-subscription.md) | update | Pauses a subscriber in a BlueFox Email list. |
| [Subscribe](actions/subscribe.md) | create | Subscribes a contact to a BlueFox Email list. |
| [Unsubscribe](actions/unsubscribe.md) | update | Unsubscribes a contact from a BlueFox Email list. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates a subscriber in a BlueFox Email list. |

