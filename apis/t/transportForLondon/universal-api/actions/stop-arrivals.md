# Transport for London: Get Stop Arrivals

Retrieves arrivals for a stop in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/stop-arrivals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/stop-arrivals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/stop-arrivals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | TfL stop point ID, such as 940GZZLUASL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "destinationName": "Ava Chen",
      "expectedArrival": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lineId": "string",
      "lineName": "Ava Chen",
      "timeToStation": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinationName` | string |  |
| `expectedArrival` | date |  |
| `id` | string |  |
| `lineId` | string |  |
| `lineName` | string |  |
| `timeToStation` | number |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /StopPoint/:id/Arrivals` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stop-arrivals.md) for the provider-specific parameters and requirements.

