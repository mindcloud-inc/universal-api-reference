# <img src="https://images.mindcloud.co/apps/icons/boomerang-messaging-icon-filled-256_1777496140937.png" alt="boomApp Connect logo" width="28" height="28"> boomApp Connect: Universal API

Boost customer engagement with Boomerang SMS, voice, and email messaging workflows through the boomApp Connect API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boomAppConnect/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://boomerangmessaging.com/products/boomapp-connect/
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/boomappconnect/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Message Responses](actions/retrieve-message-responses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-message-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Delivery Status

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Delivery Status Updates](actions/retrieve-delivery-status-updates.md) | read | Retrieves outbound delivery status updates from boomApp Connect. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Creates an email message in boomApp Connect. |

### Inbound Message

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Inbound Campaign Messages](actions/retrieve-inbound-campaign-messages.md) | read | Retrieves inbound campaign messages from boomApp Connect. |

### Masked Two-way Sms Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Create Masked Two-Way SMS Thread](actions/create-masked-two-way-sms-thread.md) | create | Creates a masked two-way SMS thread in boomApp Connect. |

### Message Response

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Message Responses](actions/retrieve-message-responses.md) | read | Retrieves responses to outbound messages from boomApp Connect. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS From Custom Number](actions/send-sms-from-custom-number.md) | create | Creates an SMS message from a custom number in boomApp Connect. |
| [Send SMS One-Way](actions/send-sms-one-way.md) | create | Creates a one-way SMS message in boomApp Connect. |
| [Send SMS Two-Way](actions/send-sms-two-way.md) | create | Creates a two-way SMS message in boomApp Connect. |

### Voice Call

| Action | Operation | Description |
| --- | --- | --- |
| [Make Voice Call](actions/make-voice-call.md) | create | Creates a text-to-speech voice call in boomApp Connect. |

