# HotspotSystem: List Location Options

Retrieves the resource owner's locations as options from HotspotSystem.

```
POST https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-location-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HotspotSystem `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-location-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-location-options/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Location option ID. |
| `name` | string | Location option label. |

## Native endpoint

Through the native HotspotSystem API, this operation is `GET /locations/options` (base URL `https://api.hotspotsystem.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-location-options.md) for the provider-specific parameters and requirements.

