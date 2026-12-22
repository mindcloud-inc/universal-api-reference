# Browse AI: List Robots

Retrieves robots from Browse AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/list-robots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browse AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/list-robots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/list-robots/run', {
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
      "createdAt": 1,
      "id": "string",
      "inputParameters": [
        {}
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Robot creation date and time in the form of a Unix timestamp |
| `id` | string | Unique robot ID |
| `inputParameters` | array<object> |  |
| `name` | string | Robot name |

## Native endpoint

Through the native Browse AI API, this operation is `GET /robots` (base URL `https://api.browse.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-robots.md) for the provider-specific parameters and requirements.

