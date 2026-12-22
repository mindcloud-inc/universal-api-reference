# <img src="https://images.mindcloud.co/apps/icons/simple-circ_1776371462234.png" alt="SimpleCirc logo" width="28" height="28"> SimpleCirc: Universal API

SimpleCirc helps magazine publishers manage subscribers, subscriptions, and mailing addresses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleCirc/latest
- **Category:** Support / Customer Success
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simplecirc.com
- **Vendor API docs:** https://simplecirc.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subscribers](actions/list-subscribers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleCirc/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Address](actions/create-or-update-address.md) | create | Creates or updates a subscriber address in SimpleCirc. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in SimpleCirc. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves a list of subscribers from SimpleCirc. |
| [Retrieve Subscriber](actions/retrieve-subscriber.md) | read | Retrieves details for a subscriber from SimpleCirc. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in SimpleCirc. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in SimpleCirc, or renews an existing one. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in SimpleCirc. |

