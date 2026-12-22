# Rachio Smart Lighting Controller: Set Lighting Zone Desired Dimming Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/rachioSmartLightingController/actions/set-lighting-zone-desired-dimming-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rachio Smart Lighting Controller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rachioSmartLightingController/actions/set-lighting-zone-desired-dimming-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rachioSmartLightingController/actions/set-lighting-zone-desired-dimming-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `desired_dimming_settings` | string | no |  |
| `id` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rachio Smart Lighting Controller API returns.

## Native endpoint

Through the native Rachio Smart Lighting Controller API, this operation is `PUT https://cloud-rest.rach.io/lighting/setLightingZoneDesiredDimmingSettings` (base URL `https://cloud-rest.rach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-lighting-zone-desired-dimming-settings.md) for the provider-specific parameters and requirements.

