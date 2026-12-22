# Intradesk: List Task Statuses

Retrieves task statuses from Intradesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intradesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-statuses/run', {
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
      "id": 1,
      "isArchived": true,
      "isCompletion": true,
      "isCoordination": true,
      "isFinal": true,
      "isStartTimeTracking": true,
      "name": "Ava Chen",
      "sortOrder": "string",
      "uiColorCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isArchived` | boolean |  |
| `isCompletion` | boolean |  |
| `isCoordination` | boolean |  |
| `isFinal` | boolean |  |
| `isStartTimeTracking` | boolean |  |
| `name` | string |  |
| `sortOrder` | string |  |
| `uiColorCode` | string |  |

## Native endpoint

Through the native Intradesk API, this operation is `GET /taskform/api/Statuses` (base URL `https://apigw.intradesk.ru`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-statuses.md) for the provider-specific parameters and requirements.

