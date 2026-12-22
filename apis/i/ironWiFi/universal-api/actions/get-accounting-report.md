# IronWiFi: Get Accounting Report

Retrieves RADIUS accounting logs from IronWiFi.

```
POST https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/get-accounting-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IronWiFi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/get-accounting-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/get-accounting-report/run', {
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
      "graph": {},
      "id": "string",
      "links": {},
      "scheduledReports": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `graph` | object | Graph configuration and dataset metadata for the accounting report. |
| `id` | string | IronWiFi report identifier. |
| `links` | object | HAL link metadata returned by IronWiFi. |
| `scheduledReports` | array<object> | Scheduled report runs configured for this report. |

## Native endpoint

Through the native IronWiFi API, this operation is `GET /reports/111` (base URL `https://console.ironwifi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accounting-report.md) for the provider-specific parameters and requirements.

