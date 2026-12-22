# USGS Earthquake Hazards: Get Event API Parameters

Retrieves event API parameters from USGS Earthquake Hazards.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-event-api-parameters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USGS Earthquake Hazards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-event-api-parameters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-event-api-parameters/run', {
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
      "formats": [
        "string"
      ],
      "parameters": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formats` | array<string> | Supported response formats. |
| `parameters` | object | Known enumerated parameter values for the event interface. |

## Native endpoint

Through the native USGS Earthquake Hazards API, this operation is `GET /fdsnws/event/1/application.json` (base URL `https://earthquake.usgs.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-api-parameters.md) for the provider-specific parameters and requirements.

