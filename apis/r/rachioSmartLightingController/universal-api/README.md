# <img src="https://images.mindcloud.co/apps/icons/idkhll1p0h-1776372894554_1776372899363.png" alt="Rachio Smart Lighting Controller logo" width="28" height="28"> Rachio Smart Lighting Controller: Universal API

Manage Rachio smart lighting zones, scenes, and programs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rachioSmartLightingController/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rachio.com/products/smart-lighting-controller
- **Vendor API docs:** https://rachio.readme.io/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Person ID](actions/get-current-person-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rachioSmartLightingController/actions/get-current-person-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Update Lighting Controller](actions/update-lighting-controller.md) | update |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lighting Zone Group](actions/create-lighting-zone-group.md) | create |  |
| [Delete Lighting Zone Group](actions/delete-lighting-zone-group.md) | delete |  |
| [Update Lighting Zone Group](actions/update-lighting-zone-group.md) | update |  |

### Lighting Area

| Action | Operation | Description |
| --- | --- | --- |
| [List Lighting Areas](actions/list-lighting-areas.md) | read |  |

### Lighting Program

| Action | Operation | Description |
| --- | --- | --- |
| [List Lighting Programs](actions/list-lighting-programs.md) | read |  |

### Lighting Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Lighting Zones](actions/list-lighting-zones.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Person Details](actions/get-current-person-details.md) | read |  |
| [Get Current Person ID](actions/get-current-person-id.md) | read |  |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lighting Program](actions/create-lighting-program.md) | create |  |
| [Delete Lighting Program](actions/delete-lighting-program.md) | delete |  |
| [Update Lighting Program](actions/update-lighting-program.md) | update |  |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Properties](actions/list-properties.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Lighting Scene](actions/activate-lighting-scene.md) | update |  |
| [Create Lighting Scene](actions/create-lighting-scene.md) | create |  |
| [Deactivate Lighting Scene](actions/deactivate-lighting-scene.md) | update |  |
| [Delete Lighting Scene](actions/delete-lighting-scene.md) | delete |  |
| [Set Lighting Zone Desired Dimming Settings](actions/set-lighting-zone-desired-dimming-settings.md) | update |  |
| [Set Lighting Zone Dimming Levels](actions/set-lighting-zone-dimming-levels.md) | update |  |
| [Set Lighting Zone States](actions/set-lighting-zone-states.md) | update |  |
| [Update Lighting Scene](actions/update-lighting-scene.md) | update |  |
| [Update Lighting Zone](actions/update-lighting-zone.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete All Webhooks](actions/delete-all-webhooks.md) | delete |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Webhook Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Event Types](actions/list-webhook-event-types.md) | read |  |

