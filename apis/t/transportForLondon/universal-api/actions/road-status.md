# Transport for London: Get Road Status

Retrieves road status for selected roads in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | string | yes | Comma-separated TfL road IDs, such as A1,A2. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounds": "string",
      "displayName": "Ava Chen",
      "envelope": "string",
      "id": "string",
      "statusAggregationEndDate": "2026-05-07T12:00:00.000Z",
      "statusAggregationStartDate": "2026-05-07T12:00:00.000Z",
      "statusSeverity": "string",
      "statusSeverityDescription": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounds` | string |  |
| `displayName` | string |  |
| `envelope` | string |  |
| `id` | string |  |
| `statusAggregationEndDate` | date |  |
| `statusAggregationStartDate` | date |  |
| `statusSeverity` | string |  |
| `statusSeverityDescription` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Road/:ids/Status` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/road-status.md) for the provider-specific parameters and requirements.

