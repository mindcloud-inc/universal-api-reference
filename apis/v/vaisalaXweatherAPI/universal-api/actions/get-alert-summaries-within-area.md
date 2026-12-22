# Vaisala Xweather: Get Alert Summaries Within Area

Retrieves alert summaries within an area from Vaisala Xweather API.

```
POST https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-alert-summaries-within-area/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vaisala Xweather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-alert-summaries-within-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "p": "25.7617,-80.1918"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-alert-summaries-within-area/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "p": "25.7617,-80.1918"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `p` | string | yes | Circle center, bounding box, or polygon defining the search area. Example: `25.7617,-80.1918`. |
| `radius` | string | no | Radius used with center-point within searches. Example: `25mi`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "summary": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `summary` | object |  |

## Native endpoint

Through the native Vaisala Xweather API, this operation is `GET /alerts/summary/within` (base URL `https://data.api.xweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-alert-summaries-within-area.md) for the provider-specific parameters and requirements.

