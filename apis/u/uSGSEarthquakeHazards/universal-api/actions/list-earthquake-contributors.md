# USGS Earthquake Hazards: List Earthquake Contributors

Retrieves available earthquake contributors from USGS Earthquake Hazards.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/list-earthquake-contributors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USGS Earthquake Hazards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/list-earthquake-contributors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/list-earthquake-contributors/run', {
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
      "contributors": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contributors` | array<string> | Available event contributors. |

## Native endpoint

Through the native USGS Earthquake Hazards API, this operation is `GET /fdsnws/event/1/contributors` (base URL `https://earthquake.usgs.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-earthquake-contributors.md) for the provider-specific parameters and requirements.

