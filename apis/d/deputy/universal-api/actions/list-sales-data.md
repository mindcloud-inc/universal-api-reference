# Deputy: List Sales Data

Retrieves raw sales metrics from Deputy.

```
POST https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-sales-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deputy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-sales-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "areas": "string",
    "end": 1,
    "start": 1,
    "types": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-sales-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "areas": "string",
      "end": 1,
      "start": 1,
      "types": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `areas` | string | yes | Comma-separated Deputy area IDs. |
| `end` | number | yes | Unix timestamp for the end of the reporting window. |
| `start` | number | yes | Unix timestamp for the start of the reporting window. |
| `types` | string | yes | Comma-separated metric types, for example Sales or Transactions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "area": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "employee": 1,
      "id": "string",
      "location": 1,
      "modified": "2026-05-07T12:00:00.000Z",
      "reference": "string",
      "state": "string",
      "timestamp": 1,
      "type": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `area` | number |  |
| `created` | date |  |
| `employee` | number |  |
| `id` | string |  |
| `location` | number |  |
| `modified` | date |  |
| `reference` | string |  |
| `state` | string |  |
| `timestamp` | number |  |
| `type` | string |  |
| `value` | number |  |

## Native endpoint

Through the native Deputy API, this operation is `GET /api/v2/metrics/raw` (base URL `https://{{credentials.endpoint}}.deputy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-data.md) for the provider-specific parameters and requirements.

