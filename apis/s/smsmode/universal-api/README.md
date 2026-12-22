# <img src="https://images.mindcloud.co/apps/icons/smsmode_1776102269993.png" alt="smsmode logo" width="28" height="28"> smsmode: Universal API

smsmode provides REST APIs for SMS, RCS, account resources, credentials, consumption, transfers, and number lookup.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smsmode/latest
- **Category:** Marketing
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsmode.com/
- **Vendor API docs:** https://dev.smsmode.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organisations](actions/list-organisations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-organisations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (39)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential](actions/create-credential.md) | create |  |
| [Delete Credential](actions/delete-credential.md) | delete |  |
| [Get Credential](actions/get-credential.md) | read |  |
| [List Credentials](actions/list-credentials.md) | read |  |
| [Update Credential](actions/update-credential.md) | update |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled RCS Campaign](actions/cancel-scheduled-rcs-campaign.md) | delete |  |
| [Cancel Scheduled SMS Campaign](actions/cancel-scheduled-sms-campaign.md) | delete |  |
| [Get RCS Campaign](actions/get-rcs-campaign.md) | read |  |
| [Get SMS Campaign](actions/get-sms-campaign.md) | read |  |
| [List RCS Campaigns](actions/list-rcs-campaigns.md) | read |  |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read |  |
| [Send RCS Campaign](actions/send-rcs-campaign.md) | create |  |
| [Send SMS Campaign](actions/send-sms-campaign.md) | create |  |
| [Update Scheduled RCS Campaign](actions/update-scheduled-rcs-campaign.md) | update |  |
| [Update Scheduled SMS Campaign](actions/update-scheduled-sms-campaign.md) | update |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create |  |
| [Get Channel](actions/get-channel.md) | read |  |
| [List Channels](actions/list-channels.md) | read |  |
| [Update Channel](actions/update-channel.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled RCS Message](actions/cancel-scheduled-rcs-message.md) | delete |  |
| [Cancel Scheduled SMS Message](actions/cancel-scheduled-sms-message.md) | delete |  |
| [Get RCS Message](actions/get-rcs-message.md) | read |  |
| [Get SMS Message](actions/get-sms-message.md) | read |  |
| [List RCS Messages](actions/list-rcs-messages.md) | read |  |
| [List SMS Messages](actions/list-sms-messages.md) | read |  |
| [Send RCS Message](actions/send-rcs-message.md) | create |  |
| [Send SMS Message](actions/send-sms-message.md) | create |  |
| [Update Scheduled RCS Message](actions/update-scheduled-rcs-message.md) | update |  |
| [Update Scheduled SMS Message](actions/update-scheduled-sms-message.md) | update |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organisation](actions/create-organisation.md) | create |  |
| [Get Organisation](actions/get-organisation.md) | read |  |
| [List Organisations](actions/list-organisations.md) | read |  |
| [Update Organisation](actions/update-organisation.md) | update |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Number](actions/lookup-number.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transfer](actions/create-transfer.md) | create |  |
| [Get Consumption](actions/get-consumption.md) | read |  |
| [Get Transfer](actions/get-transfer.md) | read |  |
| [List Consumptions](actions/list-consumptions.md) | read |  |
| [List Transfers](actions/list-transfers.md) | read |  |

