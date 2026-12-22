# <img src="https://images.mindcloud.co/apps/icons/recallai_1775827276961.png" alt="Recallai logo" width="28" height="28"> Recallai: Universal API

Capture Recall.ai meeting bots, recordings, transcripts, calendars, and related workspace resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recallai/latest
- **Category:** Communication / Video Communications
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.recall.ai
- **Vendor API docs:** https://docs.recall.ai/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a new bot in Recallai. |
| [Delete Scheduled Bot](actions/delete-scheduled-bot.md) | delete | Deletes a scheduled bot from Recallai. |
| [Get Bot](actions/get-bot.md) | read | Retrieves a bot from Recallai. |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from Recallai. |
| [Update Scheduled Bot](actions/update-scheduled-bot.md) | update | Updates a scheduled bot in Recallai. |

### Bot Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bot Screenshots](actions/list-bot-screenshots.md) | read | Retrieves bot screenshots from Recallai by bot ID. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in Recallai. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from Recallai. |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar from Recallai. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from Recallai. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in Recallai. |

### Calendar Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves calendar events from Recallai. |

### Google Login

| Action | Operation | Description |
| --- | --- | --- |
| [Create Google Login](actions/create-google-login.md) | create | Creates a new Google login in Recallai. |
| [Delete Google Login](actions/delete-google-login.md) | delete | Deletes an existing Google login from Recallai. |
| [Get Google Login](actions/get-google-login.md) | read | Retrieves a Google login from Recallai. |
| [List Google Logins](actions/list-google-logins.md) | read | Retrieves Google logins from Recallai. |
| [Update Google Login](actions/update-google-login.md) | update | Updates an existing Google login in Recallai. |

### Google Login Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Google Login Group](actions/create-google-login-group.md) | create | Creates a new Google login group in Recallai. |
| [Delete Google Login Group](actions/delete-google-login-group.md) | delete | Deletes a Google login group from Recallai. |
| [Get Google Login Group](actions/get-google-login-group.md) | read | Retrieves a Google login group from Recallai. |
| [List Google Login Groups](actions/list-google-login-groups.md) | read | Retrieves Google login groups from Recallai. |
| [Update Google Login Group](actions/update-google-login-group.md) | update | Updates a Google login group in Recallai. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from Recallai. |

### Sdk Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Desktop SDK Upload](actions/create-desktop-sdk-upload.md) | create | Creates a desktop SDK upload in Recallai. |
| [Get Desktop SDK Upload](actions/get-desktop-sdk-upload.md) | read | Retrieves a desktop SDK upload from Recallai. |
| [List Desktop SDK Uploads](actions/list-desktop-sdk-uploads.md) | read | Retrieves desktop SDK uploads from Recallai. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves usage details from Recallai. |

### Zoom Oauth App

| Action | Operation | Description |
| --- | --- | --- |
| [Create Zoom OAuth App](actions/create-zoom-o-auth-app.md) | create | Creates a new Zoom OAuth app in Recallai. |
| [Delete Zoom OAuth App](actions/delete-zoom-o-auth-app.md) | delete | Deletes an existing Zoom OAuth app from Recallai. |
| [Get Zoom OAuth App](actions/get-zoom-o-auth-app.md) | read | Retrieves a Zoom OAuth app from Recallai. |
| [List Zoom OAuth Apps](actions/list-zoom-o-auth-apps.md) | read | Retrieves Zoom OAuth apps from Recallai. |
| [Update Zoom OAuth App](actions/update-zoom-o-auth-app.md) | update | Updates an existing Zoom OAuth app in Recallai. |

