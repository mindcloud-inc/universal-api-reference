# <img src="https://images.mindcloud.co/apps/icons/nvoip_1775678204649.png" alt="Nvoip logo" width="28" height="28"> Nvoip: Universal API

Manage Nvoip calls, messages, and verification workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nvoip/latest
- **Category:** Support / Contact Center
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nvoip.com.br
- **Vendor API docs:** https://nvoip.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Access Token](actions/generate-access-token.md) | create |  |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read |  |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create |  |
| [End Call](actions/end-call.md) | delete |  |

### One-time Password

| Action | Operation | Description |
| --- | --- | --- |
| [Check OTP](actions/check-otp.md) | read |  |
| [Send OTP](actions/send-otp.md) | create |  |

### Scheduled Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Scheduled SMS](actions/delete-scheduled-sms.md) | delete |  |
| [List Scheduled SMS](actions/list-scheduled-sms.md) | read |  |
| [Schedule SMS](actions/schedule-sms.md) | create |  |

### Two-factor Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Check 2FA Code](actions/check2fa-code.md) | read |  |

### Voice Blast

| Action | Operation | Description |
| --- | --- | --- |
| [Send Voice Blast](actions/send-voice-blast.md) | create |  |

