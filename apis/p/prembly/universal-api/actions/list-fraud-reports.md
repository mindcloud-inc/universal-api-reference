# Prembly: List Fraud Reports

Retrieves fraud reports from Prembly.

```
POST https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-fraud-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prembly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-fraud-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-fraud-reports/run', {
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
      "filters": {
        "category": "string",
        "search": "string",
        "status": "string"
      },
      "pagination": {
        "has_next": true,
        "has_previous": true,
        "page": 1,
        "page_size": 1,
        "total_pages": 1,
        "total_records": 1
      },
      "reports": [
        {
          "created_at": "2026-05-07T12:00:00.000Z",
          "date_of_fraud": "2026-05-07T12:00:00.000Z",
          "fraud_category": "string",
          "fraud_type": "string",
          "full_name": "Ava Chen",
          "id": "string",
          "report_id": "string",
          "status": "string",
          "status_display": "string"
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
| `filters.category` | string |  |
| `filters.search` | string |  |
| `filters.status` | string |  |
| `pagination.has_next` | boolean |  |
| `pagination.has_previous` | boolean |  |
| `pagination.page` | number |  |
| `pagination.page_size` | number |  |
| `pagination.total_pages` | number |  |
| `pagination.total_records` | number |  |
| `reports[].created_at` | date |  |
| `reports[].date_of_fraud` | date |  |
| `reports[].fraud_category` | string |  |
| `reports[].fraud_type` | string |  |
| `reports[].full_name` | string |  |
| `reports[].id` | string |  |
| `reports[].report_id` | string |  |
| `reports[].status` | string |  |
| `reports[].status_display` | string |  |

## Native endpoint

Through the native Prembly API, this operation is `GET /api/v1/fraud/reports/` (base URL `https://api.prembly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fraud-reports.md) for the provider-specific parameters and requirements.

