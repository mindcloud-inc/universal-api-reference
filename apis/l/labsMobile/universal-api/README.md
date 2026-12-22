# <img src="https://images.mindcloud.co/apps/icons/3a2a8e9a-e49b-4cef-b739-154a71e25594-8_1774974174251.png" alt="LabsMobile logo" width="28" height="28"> LabsMobile: Universal API

Send SMS messages, check account balance, and manage messaging operations through LabsMobile's SMS API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/labsMobile/latest
- **Category:** Support / Contact Center
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.labsmobile.com/
- **Vendor API docs:** https://www.labsmobile.com/en/sms-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves your LabsMobile account balance. |

### Certifiedsms

| Action | Operation | Description |
| --- | --- | --- |
| [Send Certified SMS](actions/send-certified-sms.md) | create | Sends a certified SMS message with LabsMobile. |

### Hlrresult

| Action | Operation | Description |
| --- | --- | --- |
| [HLR Check](actions/hlr-check.md) | read | Checks mobile number status and availability with LabsMobile HLR lookup. |

### Otpcode

| Action | Operation | Description |
| --- | --- | --- |
| [Check OTP Code](actions/check-otp-code.md) | read | Checks the status of an OTP code in LabsMobile. |
| [Resend OTP Code](actions/resend-otp-code.md) | create | Resends an OTP code with LabsMobile. |
| [Send OTP Code](actions/send-otp-code.md) | create | Creates and sends an OTP code with LabsMobile. |

### Otpenvironment

| Action | Operation | Description |
| --- | --- | --- |
| [List OTP Environments](actions/list-otp-environments.md) | read | Retrieves OTP environments from LabsMobile. |

### Scheduledsms

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled SMS](actions/cancel-scheduled-sms.md) | delete | Cancels a scheduled SMS message in LabsMobile. |
| [Schedule SMS](actions/schedule-sms.md) | create | Schedules an SMS message in LabsMobile. |
| [Send Scheduled SMS Now](actions/send-scheduled-sms-now.md) | update | Sends a scheduled SMS message immediately in LabsMobile. |

### Smsbatch

| Action | Operation | Description |
| --- | --- | --- |
| [Send Parameterized SMS](actions/send-parameterized-sms.md) | create | Sends a parameterized SMS message with LabsMobile. |

### Smsmessage

| Action | Operation | Description |
| --- | --- | --- |
| [Send Long SMS](actions/send-long-sms.md) | create | Sends a concatenated long SMS message with LabsMobile. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message with LabsMobile. |
| [Send Test SMS](actions/send-test-sms.md) | create | Sends a simulated SMS message with LabsMobile. |
| [Send Unicode SMS](actions/send-unicode-sms.md) | create | Sends a Unicode SMS message with LabsMobile. |

### Smsprice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country Prices](actions/get-country-prices.md) | read | Retrieves SMS prices for specific countries from LabsMobile. |
| [Get Global Price List](actions/get-global-price-list.md) | read | Retrieves the global SMS price list from LabsMobile. |

