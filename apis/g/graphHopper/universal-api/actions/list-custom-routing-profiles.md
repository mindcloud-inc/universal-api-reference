# GraphHopper: List Custom Routing Profiles

Retrieves custom routing profiles from GraphHopper.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/list-custom-routing-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GraphHopper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/list-custom-routing-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/list-custom-routing-profiles/run', {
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
      "bounds": {},
      "custom_model": {},
      "id": "string",
      "profile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounds` | object | Profile bounds. |
| `custom_model` | object | Custom model. |
| `id` | string | Custom profile ID. |
| `profile` | string | Custom profile name. |

## Native endpoint

Through the native GraphHopper API, this operation is `GET /profiles` (base URL `https://graphhopper.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-routing-profiles.md) for the provider-specific parameters and requirements.

