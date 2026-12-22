# <img src="https://images.mindcloud.co/apps/icons/webinar-geek_1773334492125.png" alt="WebinarGeek logo" width="28" height="28"> WebinarGeek: Universal API

Manage webinars, broadcasts, subscribers, and webinar engagement

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webinarGeek/latest
- **Category:** Communication / Video Communications
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webinargeek.com
- **Vendor API docs:** https://webinargeek.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account Metadata](actions/retrieve-account-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-account-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account Metadata](actions/retrieve-account-metadata.md) | read |  |

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [List Broadcasts](actions/list-broadcasts.md) | read |  |
| [Retrieve Broadcast](actions/retrieve-broadcast.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Payments](actions/list-subscription-payments.md) | read |  |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Questions](actions/list-questions.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read |  |
| [Subscribe to Broadcast](actions/subscribe-to-broadcast.md) | create |  |

### Webinar

| Action | Operation | Description |
| --- | --- | --- |
| [List Webinars](actions/list-webinars.md) | read |  |
| [Retrieve Webinar](actions/retrieve-webinar.md) | read |  |

