# <img src="https://images.mindcloud.co/apps/icons/app-icon3_1777311625410.png" alt="Smsmobileapi logo" width="28" height="28"> Smsmobileapi: Universal API

SMSMobileAPI turns connected mobile phones into SMS, call, notification, and messaging gateways that you can automate through a dashboard and REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smsmobileapi/latest
- **Category:** Support / Contact Center
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smsmobileapi.com/
- **Vendor API docs:** https://smsmobileapi.com/documentations-api-smsmobileapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Connected Mobiles](actions/list-connected-mobiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-connected-mobiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [List Missed Calls](actions/list-missed-calls.md) | read | Retrieves missed calls from Smsmobileapi. |

### Connected Mobile

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Mobiles](actions/list-connected-mobiles.md) | read | Retrieves connected gateway mobiles from Smsmobileapi. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS Conversations](actions/list-sms-conversations.md) | read | Retrieves SMS conversations from Smsmobileapi. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List API Sent SMS](actions/list-api-sent-sms.md) | read | Retrieves SMS messages sent through Smsmobileapi. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Smsmobileapi. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Set WhatsApp Retrieval Status](actions/set-whatsapp-retrieval-status.md) | update | Updates WhatsApp retrieval status in Smsmobileapi. |

