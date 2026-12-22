# <img src="https://images.mindcloud.co/apps/icons/cropped-time-buzzer-symbol-3-32x32_1774304606340.png" alt="timeBuzzer logo" width="28" height="28"> timeBuzzer: Universal API

Track time, manage projects, tasks, and customers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timeBuzzer/latest
- **Category:** Productivity / Project Management
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timebuzzer.com
- **Vendor API docs:** https://my.timebuzzer.com/doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Account](actions/get-my-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeBuzzer/actions/get-my-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Account](actions/get-my-account.md) | read |  |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create |  |
| [Delete Activity](actions/delete-activity.md) | delete |  |
| [List Activities](actions/list-activities.md) | read |  |
| [Search Activities](actions/search-activities.md) | read |  |
| [Update Activity](actions/update-activity.md) | update |  |

### Layer

| Action | Operation | Description |
| --- | --- | --- |
| [List Layers](actions/list-layers.md) | read |  |

### Tile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tile](actions/create-tile.md) | create |  |
| [Get Tile](actions/get-tile.md) | read |  |
| [List Tiles](actions/list-tiles.md) | read |  |
| [Search Tiles](actions/search-tiles.md) | read |  |
| [Update Tile](actions/update-tile.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Configuration](actions/create-webhook-configuration.md) | create |  |
| [Delete Webhook Configuration](actions/delete-webhook-configuration.md) | delete |  |
| [Delete Webhook Configuration By URL](actions/delete-webhook-configuration-by-url.md) | delete |  |
| [List Webhook Configurations](actions/list-webhook-configurations.md) | read |  |
| [Update Webhook Configuration](actions/update-webhook-configuration.md) | update |  |

