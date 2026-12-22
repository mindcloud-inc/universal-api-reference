# serviceminder.io: Get Data Subscriber Forecasts

Retrieves data subscriber forecasts from ServiceMinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-data-subscriber-forecasts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-data-subscriber-forecasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-data-subscriber-forecasts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | date | no | Forecast start date. |
| `throughDate` | date | no | Forecast end date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "organizations": [
        {}
      ],
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `organizations` | array<object> |  |
| `resultCode` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /datasubscriber/forecasts` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-subscriber-forecasts.md) for the provider-specific parameters and requirements.

