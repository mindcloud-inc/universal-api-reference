# NextBus: Get Predictions For Multiple Stops

Retrieves stop predictions from NextBus for multiple stops.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-for-multiple-stops/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextBus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-for-multiple-stops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agencyTag": "glendale",
    "routeAndStop": "01|gtc_d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-for-multiple-stops/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agencyTag": "glendale",
      "routeAndStop": "01|gtc_d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agencyTag` | string | yes | Default: `glendale`. |
| `routeAndStop` | string | yes | Route tag and stop tag joined with a pipe, for example 01\|gtc_d. Default: `01\|gtc_d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agencyTitle": "string",
      "direction": [
        {}
      ],
      "routeTag": "string",
      "routeTitle": "string",
      "stopTag": "string",
      "stopTitle": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agencyTitle` | string |  |
| `direction` | array<object> |  |
| `routeTag` | string |  |
| `routeTitle` | string |  |
| `stopTag` | string |  |
| `stopTitle` | string |  |

## Native endpoint

Through the native NextBus API, this operation is `GET /publicXMLFeed` (base URL `https://retro.umoiq.com/service`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-predictions-for-multiple-stops.md) for the provider-specific parameters and requirements.

