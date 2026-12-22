# CallPage: Get Manager

Retrieves a single manager from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-manager/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-manager/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1,
    "widgetId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-manager/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1,
      "widgetId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes |  |
| `widgetId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "business_times": [
        {}
      ],
      "departments": [
        {}
      ],
      "enabled": true,
      "id": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `business_times` | array<object> |  |
| `departments` | array<object> |  |
| `enabled` | boolean |  |
| `id` | number |  |
| `user` | object |  |

## Native endpoint

Through the native CallPage API, this operation is `GET /managers/get` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-manager.md) for the provider-specific parameters and requirements.

