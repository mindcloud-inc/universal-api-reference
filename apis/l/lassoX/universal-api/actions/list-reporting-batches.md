# Lasso X: List Reporting Batches

Retrieves reporting batches from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reporting-batches/run', {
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
      "": [
        {
          "archived": true,
          "batchSize": 1,
          "completionPercentage": 1,
          "emailFormat": "ava@example.com",
          "id": "string",
          "name": "Ava Chen",
          "notificationEmail": "ava@example.com",
          "notificationWebHookUrl": "https://example.com",
          "scheduledTime": "2026-05-07T12:00:00.000Z",
          "status": "string",
          "timestamp": "2026-05-07T12:00:00.000Z",
          "type": "string"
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
| `[].archived` | boolean |  |
| `[].batchSize` | number |  |
| `[].completionPercentage` | number |  |
| `[].emailFormat` | string |  |
| `[].id` | string |  |
| `[].name` | string |  |
| `[].notificationEmail` | string |  |
| `[].notificationWebHookUrl` | string |  |
| `[].scheduledTime` | date |  |
| `[].status` | string |  |
| `[].timestamp` | date |  |
| `[].type` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /apps/reporting/batches` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reporting-batches.md) for the provider-specific parameters and requirements.

