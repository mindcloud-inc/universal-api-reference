# 2Smart Cloud: List timelines number



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-timelines-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-timelines-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "topic": "string",
    "period": "string",
    "interval": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-timelines-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "topic": "string",
      "period": "string",
      "interval": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topic` | string | yes | Metric topic in broker |
| `period` | string | yes | Requested period |
| `interval` | string | yes | Requested interval |
| `limit` | number | no | The number of rows to return |
| `offset` | number | no | Pagination offset |
| `fromTime` | date | no | Starting from datetime YYYY-MM-DDTHH:MM:SSZ (RFC3339) |
| `toTime` | date | no | Till datetime YYYY-MM-DDTHH:MM:SSZ (RFC3339) |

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
| `data` | array<object> | Timeline result rows |
| `meta` | object | Pagination metadata |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `GET /timelines/number` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-timelines-number.md) for the provider-specific parameters and requirements.

