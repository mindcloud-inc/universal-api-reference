# <img src="https://images.mindcloud.co/apps/icons/images-8_1775150520665.png" alt="TeleSign logo" width="28" height="28"> TeleSign: Universal API

TeleSign provides messaging, phone verification, number intelligence, and identity APIs for customer engagement and fraud prevention.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teleSign/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.telesign.com/
- **Vendor API docs:** https://developer.telesign.com/enterprise/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Phone Number Channel Capability](actions/check-phone-number-channel-capability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-channel-capability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "phoneNumber": "string"
  }
}'
```

## Actions (30)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Messaging Template](actions/create-messaging-template.md) | create |  |
| [Get All Messaging Templates](actions/get-all-messaging-templates.md) | read |  |
| [Get Messaging Template](actions/get-messaging-template.md) | read |  |
| [Get Messaging Transaction Status](actions/get-messaging-transaction-status.md) | read |  |
| [Get Recordings List By Date Range](actions/get-recordings-list-by-date-range.md) | read |  |
| [Get Recordings List For A Call](actions/get-recordings-list-for-a-call.md) | read |  |
| [Get SMS Transaction Status](actions/get-sms-transaction-status.md) | read |  |
| [Report SMS Completion](actions/report-sms-completion.md) | update |  |
| [Send Advanced Message](actions/send-advanced-message.md) | create |  |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create |  |
| [Send SMS Message](actions/send-sms-message.md) | create |  |
| [Send Voice Action](actions/send-voice-action.md) | create |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Check Phone Number Channel Capability](actions/check-phone-number-channel-capability.md) | read |  |
| [Check Phone Number RBM Capability](actions/check-phone-number-rbm-capability.md) | read |  |
| [Create Masked SMS Session](actions/create-masked-sms-session.md) | create |  |
| [Create Masked Voice SMS Session](actions/create-masked-voice-sms-session.md) | create |  |
| [End App Verify Call](actions/end-app-verify-call.md) | update |  |
| [Get App Verify Transaction Status](actions/get-app-verify-transaction-status.md) | read |  |
| [Get Phone Live Status](actions/get-phone-live-status.md) | read |  |
| [Get SMS Verify Transaction Status](actions/get-sms-verify-transaction-status.md) | read |  |
| [Get Voice Verify Transaction Status](actions/get-voice-verify-transaction-status.md) | read |  |
| [Report SMS Verify Completion](actions/report-sms-verify-completion.md) | update |  |
| [Report Unknown Caller ID](actions/report-unknown-caller-id.md) | update |  |
| [Report Voice Verify Completion](actions/report-voice-verify-completion.md) | update |  |
| [Request Phone Number Info](actions/request-phone-number-info.md) | create |  |
| [Request Phone Number Info In Path](actions/request-phone-number-info-in-path.md) | create |  |
| [Send App Verify Code](actions/send-app-verify-code.md) | create |  |
| [Send SMS Verification Code](actions/send-sms-verification-code.md) | create |  |
| [Send Voice Verification Code](actions/send-voice-verification-code.md) | create |  |
| [Submit Phone Number For Intelligence](actions/submit-phone-number-for-intelligence.md) | create |  |

