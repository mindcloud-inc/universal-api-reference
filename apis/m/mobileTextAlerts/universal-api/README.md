# <img src="https://images.mindcloud.co/apps/icons/mobile-text-alerts_1774019350767.png" alt="Mobile Text Alerts logo" width="28" height="28"> Mobile Text Alerts: Universal API

Send and manage SMS messaging through Mobile Text Alerts using a bearer API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mobileTextAlerts/latest
- **Category:** Support / Contact Center
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mobile-text-alerts.com
- **Vendor API docs:** https://developers.mobile-text-alerts.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mobileTextAlerts/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Api Key Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Retrieves API key verification details from Mobile Text Alerts. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [List Deliveries](actions/list-deliveries.md) | read | Retrieves message deliveries from Mobile Text Alerts. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Creates a message in Mobile Text Alerts. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Mobile Text Alerts. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from Mobile Text Alerts. |
| [Get Subscriber](actions/get-subscriber.md) | read | Finds a subscriber in Mobile Text Alerts by ID, number, or email. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from Mobile Text Alerts. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Mobile Text Alerts. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Mobile Text Alerts. |

