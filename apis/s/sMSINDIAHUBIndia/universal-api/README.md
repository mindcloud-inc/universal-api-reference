# <img src="https://images.mindcloud.co/apps/icons/smsindiahub-icon_1776887118043.jpeg" alt="SMSINDIAHUB (India) logo" width="28" height="28"> SMSINDIAHUB (India): Universal API

SMSINDIAHUB (India) is an India-focused A2P messaging provider offering domestic HTTP SMS APIs that can authenticate with an API key, plus separate 2FA OTP endpoints with their own API-key flow.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSINDIAHUBIndia/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsindiahub.in/
- **Vendor API docs:** https://www.smsindiahub.in/api/india/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Balance](actions/check-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUBIndia/actions/check-balance/run" \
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
| [Check Balance](actions/check-balance.md) | read |  |

### Domestic Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Check Delivery Status](actions/check-delivery-status.md) | read |  |
| [Schedule Promotional SMS](actions/schedule-promotional-sms.md) | create |  |
| [Schedule Transactional SMS](actions/schedule-transactional-sms.md) | create |  |
| [Send Group SMS](actions/send-group-sms.md) | create |  |
| [Send Promotional Flash SMS](actions/send-promotional-flash-sms.md) | create |  |
| [Send Promotional SMS](actions/send-promotional-sms.md) | create |  |
| [Send Promotional Unicode SMS](actions/send-promotional-unicode-sms.md) | create |  |
| [Send Transactional Flash SMS](actions/send-transactional-flash-sms.md) | create |  |
| [Send Transactional SMS](actions/send-transactional-sms.md) | create |  |
| [Send Transactional Unicode SMS](actions/send-transactional-unicode-sms.md) | create |  |

