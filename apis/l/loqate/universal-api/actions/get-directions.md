# Loqate: Get Directions

Retrieves directions between locations from Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/get-directions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/get-directions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "finish": "string",
    "start": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/get-directions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "finish": "string",
      "start": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `finish` | string | yes | The finish location or coordinates. |
| `start` | string | yes | The start location or coordinates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "description": "string",
      "road": "string",
      "segmentNumber": 1,
      "stepDistance": 1,
      "stepNumber": 1,
      "stepTime": 1,
      "totalDistance": 1,
      "totalTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `description` | string |  |
| `road` | string |  |
| `segmentNumber` | number |  |
| `stepDistance` | number |  |
| `stepNumber` | number |  |
| `stepTime` | number |  |
| `totalDistance` | number |  |
| `totalTime` | number |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /DistancesAndDirections/Interactive/Directions/v2.00/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-directions.md) for the provider-specific parameters and requirements.

