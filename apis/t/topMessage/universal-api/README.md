# <img src="https://images.mindcloud.co/apps/icons/logo_1775158757146.png" alt="TopMessage logo" width="28" height="28"> TopMessage: Universal API

Send and retrieve SMS and WhatsApp messages, manage messaging workflows, and track message activity with TopMessage.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/topMessage/latest
- **Category:** Support / Contact Center
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://topmessage.com/
- **Vendor API docs:** https://topmessage.com/documentation-api/send-message

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message By ID](actions/get-message-by-id.md) | read | Retrieves a message by ID from TopMessage. |
| [List Messages](actions/list-messages.md) | read | Retrieves sent and received messages from TopMessage. |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create | Creates a bulk SMS message in TopMessage. |
| [Send Scheduled SMS](actions/send-scheduled-sms.md) | create | Creates a scheduled SMS message in TopMessage. |
| [Send Simple SMS](actions/send-simple-sms.md) | create | Creates a simple SMS message in TopMessage. |
| [Send SMS Template Message](actions/send-sms-template-message.md) | create | Creates an SMS template message in TopMessage. |
| [Send SMS With Shortened Links](actions/send-sms-with-shortened-links.md) | create | Creates an SMS message with shortened links in TopMessage. |
| [Send Verification SMS](actions/send-verification-sms.md) | create | Creates a verification SMS message in TopMessage. |
| [Send WhatsApp Free-form Reply](actions/send-whats-app-free-form-reply.md) | create | Creates a WhatsApp free-form reply in TopMessage. |
| [Send WhatsApp Template Message](actions/send-whats-app-template-message.md) | create | Creates a WhatsApp template message in TopMessage. |
| [Verify Message Code](actions/verify-message-code.md) | read | Verifies a message code by recipient number in TopMessage. |

