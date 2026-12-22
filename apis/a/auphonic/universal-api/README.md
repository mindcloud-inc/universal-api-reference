# <img src="https://images.mindcloud.co/apps/icons/auphonic_1774557746535.png" alt="Auphonic logo" width="28" height="28"> Auphonic: Universal API

Process audio productions, manage presets, and integrate external workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/auphonic/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://auphonic.com
- **Vendor API docs:** https://auphonic.com/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Account Info](actions/get-current-user-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-current-user-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Audio Algorithm

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audio Algorithms](actions/get-audio-algorithms.md) | read | Retrieves audio algorithms from Auphonic. |

### Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Information](actions/get-api-information.md) | read | Retrieves API information from Auphonic. |

### Output File Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Output File Formats](actions/get-output-file-formats.md) | read | Retrieves output file formats from Auphonic. |

### Preset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preset](actions/create-preset.md) | create | Creates a new preset in Auphonic. |
| [Delete Preset](actions/delete-preset.md) | delete | Deletes an existing preset from Auphonic. |
| [Get Preset](actions/get-preset.md) | read | Retrieves a preset from Auphonic. |
| [List Presets](actions/list-presets.md) | read | Retrieves presets from Auphonic. |
| [Update Preset](actions/update-preset.md) | update | Updates an existing preset in Auphonic. |

### Production

| Action | Operation | Description |
| --- | --- | --- |
| [Create Production](actions/create-production.md) | create | Creates a new production in Auphonic. |
| [Delete Production](actions/delete-production.md) | delete | Deletes an existing production from Auphonic. |
| [Get Production](actions/get-production.md) | read | Retrieves a production from Auphonic. |
| [List Productions](actions/list-productions.md) | read | Retrieves productions from Auphonic. |
| [Stop Production](actions/stop-production.md) | update | Stops a production in Auphonic. |
| [Update Production](actions/update-production.md) | update | Updates an existing production in Auphonic. |

### Production Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Production Status](actions/get-production-status.md) | read | Retrieves production status from Auphonic. |
| [Get Production Status Codes](actions/get-production-status-codes.md) | read | Retrieves production status codes from Auphonic. |

### Production Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Production Webhook](actions/delete-production-webhook.md) | delete | Deletes a production webhook from Auphonic. |
| [Get Production Webhook](actions/get-production-webhook.md) | read | Retrieves a production webhook from Auphonic. |
| [Set Production Webhook](actions/set-production-webhook.md) | update | Sets a production webhook in Auphonic. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves external services from Auphonic. |

### Service Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Types](actions/get-service-types.md) | read | Retrieves service types from Auphonic. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Account Info](actions/get-current-user-account-info.md) | read | Retrieves current user account info from Auphonic. |

