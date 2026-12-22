# BKK Futar: Search Alerts

Finds active alerts in BKK Futar by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/search-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BKK Futar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/search-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/search-alerts/run', {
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
| `query` | string | no | Search query matched against alert title, description, or identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | number | no | Start of the search interval in epoch seconds. |
| `end` | number | no | End of the search interval in epoch seconds. |
| `min_result` | number | no | Minimum number of elements returned. |
| `include_references` | string | no | Reference data to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entry": {
        "alertIds": [
          "string"
        ],
        "query": "string",
        "routeIds": [
          "string"
        ],
        "stopIds": [
          "string"
        ]
      },
      "limitExceeded": true,
      "references": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entry.alertIds` | array<string> | Relevant alert IDs found by the alert search. |
| `entry.query` | string | Search query echoed by the API. |
| `entry.routeIds` | array<string> | Relevant route IDs found by the alert search. |
| `entry.stopIds` | array<string> | Relevant stop IDs found by the alert search. |
| `limitExceeded` | boolean | Whether the response exceeded the defined limit. |
| `references` | object | Included reference details. |

## Native endpoint

Through the native BKK Futar API, this operation is `GET /search.json` (base URL `https://futar.bkk.hu/api/query/v1/ws/otp/api/where`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-alerts.md) for the provider-specific parameters and requirements.

