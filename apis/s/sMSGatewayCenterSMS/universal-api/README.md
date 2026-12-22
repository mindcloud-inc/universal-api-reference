# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1775238965417.png" alt="SMSGatewayCenter SMS logo" width="28" height="28"> SMSGatewayCenter SMS: Universal API

Send SMS, WhatsApp, and voice messages, manage messaging campaigns, and retrieve account profile data with SMSGatewayCenter.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSGatewayCenterSMS/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsgatewaycenter.com/
- **Vendor API docs:** https://www.smsgatewaycenter.com/developer-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Read Profile](actions/read-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGatewayCenterSMS/actions/read-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account Status

| Action | Operation | Description |
| --- | --- | --- |
| [Read Account Status](actions/read-account-status.md) | read |  |

### Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [Activity Logs](actions/activity-logs.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Read API Key](actions/read-api-key.md) | read |  |

### Connected Device

| Action | Operation | Description |
| --- | --- | --- |
| [Read Connected Devices](actions/read-connected-devices.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Read Contacts](actions/read-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Credit History

| Action | Operation | Description |
| --- | --- | --- |
| [Read Credit History](actions/read-credit-history.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Read Groups](actions/read-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Notification Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Read Notification Settings](actions/read-notification-settings.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Read Profile](actions/read-profile.md) | read |  |

### Rate Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Read Rate Plan](actions/read-rate-plan.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Read Webhooks](actions/read-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

