# <img src="https://images.mindcloud.co/apps/icons/date-time_1776429883898.png" alt="Date & Time logo" width="28" height="28"> Date & Time: Universal API

Read public IFTTT Date & Time service metadata, trigger definitions, and public applet catalog data from IFTTT’s official public GraphQL surface. This app documents the Date & Time service; it does not execute schedules itself.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dateTime/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ifttt.com/date_and_time
- **Vendor API docs:** https://ifttt.com/date_and_time

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Date & Time Service Counts](actions/get-date-time-service-counts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/get-date-time-service-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Ifttt Applet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public Applet By ID](actions/get-public-applet-by-id.md) | read |  |
| [Get Public Applet Channels By ID](actions/get-public-applet-channels-by-id.md) | read |  |
| [Get Public Applet Ingredients By ID](actions/get-public-applet-ingredients-by-id.md) | read |  |
| [Get Public Applet Trigger By ID](actions/get-public-applet-trigger-by-id.md) | read |  |
| [List Date & Time + Android SMS Applets](actions/list-date-time-android-sms-applets.md) | read |  |
| [List Date & Time + Email Applets](actions/list-date-time-email-applets.md) | read |  |
| [List Date & Time + Email Digest Applets](actions/list-date-time-email-digest-applets.md) | read |  |
| [List Date & Time + Gmail Applets](actions/list-date-time-gmail-applets.md) | read |  |
| [List Date & Time + iOS Reminders Applets](actions/list-date-time-ios-reminders-applets.md) | read |  |
| [List Date & Time + LIFX Applets](actions/list-date-time-lifx-applets.md) | read |  |
| [List Date & Time + Notifications Applets](actions/list-date-time-notifications-applets.md) | read |  |
| [List Date & Time + Philips Hue Applets](actions/list-date-time-philips-hue-applets.md) | read |  |
| [List Date & Time + Slack Applets](actions/list-date-time-slack-applets.md) | read |  |
| [List Date & Time + X Applets](actions/list-date-time-x-applets.md) | read |  |
| [List Public Applets For Date & Time](actions/list-public-applets-for-date-time.md) | read |  |
| [List Public Applets For Trigger ID](actions/list-public-applets-for-trigger-id.md) | read |  |

### Ifttt Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Date & Time Service Counts](actions/get-date-time-service-counts.md) | read |  |
| [Get Date & Time Service Flags](actions/get-date-time-service-flags.md) | read |  |
| [Get Date & Time Service Overview](actions/get-date-time-service-overview.md) | read |  |
| [List Date & Time Channel Snapshot](actions/list-date-time-channel-snapshot.md) | read |  |

### Ifttt Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trigger Channel And Speed By ID](actions/get-trigger-channel-and-speed-by-id.md) | read |  |
| [Get Trigger Channel And Speed By Module Name](actions/get-trigger-channel-and-speed-by-module-name.md) | read |  |
| [Get Trigger Details By ID](actions/get-trigger-details-by-id.md) | read |  |
| [Get Trigger Details By Module Name](actions/get-trigger-details-by-module-name.md) | read |  |
| [Get Trigger Fields By ID](actions/get-trigger-fields-by-id.md) | read |  |
| [Get Trigger Fields By Module Name](actions/get-trigger-fields-by-module-name.md) | read |  |
| [Get Trigger Ingredients By ID](actions/get-trigger-ingredients-by-id.md) | read |  |
| [Get Trigger Ingredients By Module Name](actions/get-trigger-ingredients-by-module-name.md) | read |  |
| [List Date & Time Public Triggers](actions/list-date-time-public-triggers.md) | read |  |
| [List Date & Time Trigger Modules](actions/list-date-time-trigger-modules.md) | read |  |

