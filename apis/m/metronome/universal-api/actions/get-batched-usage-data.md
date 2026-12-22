# Metronome: Get Batched Usage Data

Retrieves batched usage data from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-batched-usage-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-batched-usage-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "windowSize": "string",
    "startingOn": "string",
    "endingBefore": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-batched-usage-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "windowSize": "string",
      "startingOn": "string",
      "endingBefore": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `windowSize` | string | yes | Aggregation window size. |
| `startingOn` | string | yes | Start of the usage window. |
| `endingBefore` | string | yes | End of the usage window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable_metric_id": "string",
      "billable_metric_name": "Ava Chen",
      "customer_id": "string",
      "end_timestamp": "2026-05-07T12:00:00.000Z",
      "start_timestamp": "2026-05-07T12:00:00.000Z",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable_metric_id` | string |  |
| `billable_metric_name` | string |  |
| `customer_id` | string |  |
| `end_timestamp` | date |  |
| `start_timestamp` | date |  |
| `value` | number |  |

## Native endpoint

Through the native Metronome API, this operation is `POST /v1/usage` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batched-usage-data.md) for the provider-specific parameters and requirements.

