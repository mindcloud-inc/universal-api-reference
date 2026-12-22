# Caltrain: Get Stop Predictions

Retrieves arrival predictions for a Caltrain stop.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/get-stop-predictions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/get-stop-predictions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stopId": "22nd_street"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/get-stop-predictions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stopId": "22nd_street"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stopId` | string | yes | Caltrain parent stop identifier such as 22nd_street. Example: `22nd_street`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `meta` | object |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /gtfs/stops/:stopId/predictions` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stop-predictions.md) for the provider-specific parameters and requirements.

