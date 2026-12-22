# CoachAccountable: List Metrics

Retrieves metrics from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | The Client whose Metrics are to be gotten. |
| `includeCompleted` | boolean | no | Set to true to include Metrics that have already been marked complete, otherwise complete Metrics will be omitted. Default: `false`. |
| `includeData` | boolean | no | Set to false in order to omit dataSet from the return value. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataMode": "string",
      "dataSet": [
        {
          "comment": "string",
          "dateOf": "2026-05-07T12:00:00.000Z",
          "value": 1
        }
      ],
      "endDate": "2026-05-07T12:00:00.000Z",
      "ID": 1,
      "name": "Ava Chen",
      "repeatRule": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "targetEnd": 1,
      "targetMode": "string",
      "targetStart": 1,
      "totalWeight": 1,
      "units": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataMode` | string |  |
| `dataSet` | array<object> |  |
| `dataSet[].comment` | string |  |
| `dataSet[].dateOf` | date |  |
| `dataSet[].value` | number |  |
| `endDate` | date |  |
| `ID` | number |  |
| `name` | string |  |
| `repeatRule` | string |  |
| `startDate` | date |  |
| `targetEnd` | number |  |
| `targetMode` | string |  |
| `targetStart` | number |  |
| `totalWeight` | number |  |
| `units` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-metrics.md) for the provider-specific parameters and requirements.

