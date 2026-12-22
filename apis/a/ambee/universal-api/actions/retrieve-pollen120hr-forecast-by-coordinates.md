# Ambee: Retrieve Pollen 120hr Forecast By Coordinates

Retrieves 120-hour pollen forecasts in Ambee by coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/ambee/actions/retrieve-pollen120hr-forecast-by-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ambee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ambee/actions/retrieve-pollen120hr-forecast-by-coordinates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lng": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ambee/actions/retrieve-pollen120hr-forecast-by-coordinates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": 1,
      "lng": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes |  |
| `lng` | number | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ambee API returns.

## Native endpoint

Through the native Ambee API, this operation is `GET /forecast/v2/pollen/120hr/by-lat-lng` (base URL `https://api.ambeedata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-pollen120hr-forecast-by-coordinates.md) for the provider-specific parameters and requirements.

