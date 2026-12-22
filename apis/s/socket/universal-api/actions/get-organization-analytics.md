# Socket: Get Organization Analytics

Retrieves organization analytics data from Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-organization-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-organization-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-organization-analytics/run', {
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
      "items": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[]` | array<object> |  |
| `items[].createdAt` | string |  |
| `items[].id` | number |  |
| `items[].organizationId` | number |  |
| `items[].repositoryId` | string |  |
| `items[].repositoryName` | string |  |
| `items[].topFiveAlertTypes` | object |  |
| `items[].totalCriticalAdded` | number |  |
| `items[].totalCriticalAlerts` | number |  |
| `items[].totalCriticalPrevented` | number |  |
| `items[].totalHighAdded` | number |  |
| `items[].totalHighAlerts` | number |  |
| `items[].totalHighPrevented` | number |  |
| `items[].totalLowAdded` | number |  |
| `items[].totalLowAlerts` | number |  |
| `items[].totalLowPrevented` | number |  |
| `items[].totalMediumAdded` | number |  |
| `items[].totalMediumAlerts` | number |  |
| `items[].totalMediumPrevented` | number |  |

## Native endpoint

Through the native Socket API, this operation is `GET /analytics/org/:filter` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-analytics.md) for the provider-specific parameters and requirements.

