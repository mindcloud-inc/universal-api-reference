# <img src="https://images.mindcloud.co/apps/icons/cj-wr-qiqj6uyk1s5cs-zazht-idk0s_1776276875462.png" alt="Meetstream AI logo" width="28" height="28"> Meetstream AI: Universal API

Join meetings, capture transcripts, recordings, and meeting metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/meetstreamAI/latest
- **Category:** Communication / Video Communications
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://meetstream.ai
- **Vendor API docs:** https://docs.meetstream.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a new bot in Meetstream AI. |
| [Delete Scheduled Bot](actions/delete-scheduled-bot.md) | delete | Deletes a scheduled bot from Meetstream AI. |
| [Get Audio Streams](actions/get-audio-streams.md) | read | Retrieves bot audio streams from Meetstream AI. |
| [Get Bot Audio](actions/get-bot-audio.md) | read | Retrieves bot audio from Meetstream AI. |
| [Get Bot Chats](actions/get-bot-chats.md) | read | Retrieves bot chats from Meetstream AI. |
| [Get Bot Details](actions/get-bot-details.md) | read | Retrieves bot details from Meetstream AI. |
| [Get Bot Screenshots](actions/get-bot-screenshots.md) | read | Retrieves bot screenshots from Meetstream AI. |
| [Get Bot Status](actions/get-bot-status.md) | read | Retrieves a bot status from Meetstream AI. |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from Meetstream AI. |
| [Remove Bot](actions/remove-bot.md) | delete | Deletes an active bot from Meetstream AI. |
| [Reschedule Bot](actions/reschedule-bot.md) | update | Updates a scheduled bot in Meetstream AI. |

### Google Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Domains](actions/list-google-domains.md) | read | Retrieves Google domains from Meetstream AI. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Cron](actions/disable-cron.md) | update | Updates calendar auto-scheduling in Meetstream AI. |
| [Setup Cron](actions/setup-cron.md) | update | Updates calendar auto-scheduling in Meetstream AI. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [List Transcriptions](actions/list-transcriptions.md) | read | Retrieves bot transcriptions from Meetstream AI. |

