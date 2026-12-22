# CallTrackingMetrics: Get Tracking Source Details

Retrieves tracking source details from CallTrackingMetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/get-tracking-source-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallTrackingMetrics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/get-tracking-source-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/get-tracking-source-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceId` | string | yes | The CallTrackingMetrics tracking source ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "description": "string",
      "filterId": 1,
      "geoMode": "string",
      "id": "string",
      "name": "Ava Chen",
      "online": true,
      "position": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `description` | string |  |
| `filterId` | number |  |
| `geoMode` | string |  |
| `id` | string |  |
| `name` | string |  |
| `online` | boolean |  |
| `position` | number |  |
| `url` | string |  |

## Native endpoint

Through the native CallTrackingMetrics API, this operation is `GET /accounts/:accountId/sources/:sourceId.json` (base URL `https://api.calltrackingmetrics.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-source-details.md) for the provider-specific parameters and requirements.

