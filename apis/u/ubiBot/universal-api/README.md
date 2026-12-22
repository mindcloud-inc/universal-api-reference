# <img src="https://images.mindcloud.co/apps/icons/ubi-bot_1776447515433.png" alt="UbiBot logo" width="28" height="28"> UbiBot: Universal API

Connect UbiBot environmental monitoring devices to list channels, inspect device metadata, review feed summaries, manage channel API keys, upload channel icons, import feed data, and send supported device commands.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ubiBot/latest
- **Category:** IT Operations / Observability
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ubibot.com
- **Vendor API docs:** https://www.ubibot.com/platform-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Supported Timezones](actions/list-supported-timezones.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/list-supported-timezones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel and its latest sensor data from UbiBot. |
| [List Channels](actions/list-channels.md) | read | Retrieves available channels from UbiBot. |

### Channel Icon

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Channel Icon From Base64](actions/upload-channel-icon-from-base64.md) | update | Updates a channel icon from a Base64 string in UbiBot. |

### Channel Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Keys](actions/list-channel-keys.md) | read | Retrieves channel API keys from UbiBot. |

### Command

| Action | Operation | Description |
| --- | --- | --- |
| [Add Command](actions/add-command.md) | create | Creates a device command in UbiBot. |

### Feed Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Feeds From CSV](actions/import-feeds-from-csv.md) | create | Imports channel feeds from a CSV file in UbiBot. |

### Feed Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Feed Summaries](actions/get-channel-feed-summaries.md) | read | Retrieves channel feed summaries from UbiBot. |

### Read Key

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Channel Read Key](actions/generate-channel-read-key.md) | create | Creates a channel read-only key in UbiBot. |

### Read-only Key

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Channel Read-only Key](actions/delete-channel-read-only-key.md) | delete | Deletes a channel read-only key from UbiBot. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Timezones](actions/list-supported-timezones.md) | read | Retrieves supported platform timezones from UbiBot. |

