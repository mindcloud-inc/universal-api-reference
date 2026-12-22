# QDS: Get Dashboard Report



```
POST https://connect.mindcloud.co/v2/universal/apps/qDS/actions/get-dashboard-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QDS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qDS/actions/get-dashboard-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qDS/actions/get-dashboard-report/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "response_rate": 1,
      "score_counts": [
        {
          "count": 1,
          "score": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response_rate` | number |  |
| `score_counts[].count` | number |  |
| `score_counts[].score` | number |  |

## Native endpoint

Through the native QDS API, this operation is `GET /reports/dashboard` (base URL `https://qdsapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dashboard-report.md) for the provider-specific parameters and requirements.

