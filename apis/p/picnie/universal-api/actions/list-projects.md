# Picnie: List Projects

Retrieves your project list from Picnie.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/list-projects/run', {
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
      "data": [
        {
          "datetimeCreated": "string",
          "id": "string",
          "isActive": "string",
          "name": "Ava Chen",
          "type": "string",
          "userId": "string"
        }
      ],
      "error": true,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].datetimeCreated` | string |  |
| `data[].id` | string |  |
| `data[].isActive` | string |  |
| `data[].name` | string |  |
| `data[].type` | string |  |
| `data[].userId` | string |  |
| `error` | boolean |  |
| `message` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /get-my-projects` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

