# NextBus: Get Predictions By Stop ID

Retrieves stop predictions from NextBus by stop ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-by-stop-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextBus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-by-stop-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agencyTag": "glendale",
    "stopId": "136"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/get-predictions-by-stop-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agencyTag": "glendale",
      "stopId": "136"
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
| `stopId` | string | yes | Default: `136`. |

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
      "dirTitleBecauseNoPredictions": "string",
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
| `dirTitleBecauseNoPredictions` | string |  |
| `routeTag` | string |  |
| `routeTitle` | string |  |
| `stopTag` | string |  |
| `stopTitle` | string |  |

## Native endpoint

Through the native NextBus API, this operation is `GET /publicXMLFeed` (base URL `https://retro.umoiq.com/service`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-predictions-by-stop-id.md) for the provider-specific parameters and requirements.

