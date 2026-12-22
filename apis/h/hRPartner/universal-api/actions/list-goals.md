# HR Partner: List Goals



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-goals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-goals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-goals/run', {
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
      "currentValue": 1,
      "description": "string",
      "dueAt": "2026-05-07T12:00:00.000Z",
      "employee": {},
      "id": 1,
      "isActive": true,
      "isCompleted": true,
      "scope": "string",
      "targetValue": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentValue` | number |  |
| `description` | string |  |
| `dueAt` | date |  |
| `employee` | object |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isCompleted` | boolean |  |
| `scope` | string |  |
| `targetValue` | number |  |
| `type` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /goals` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-goals.md) for the provider-specific parameters and requirements.

