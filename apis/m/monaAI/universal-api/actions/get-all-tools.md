# Mona AI: Get All Tools

Retrieves all tools from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-all-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-all-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-all-tools/run', {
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
      "count": {
        "total": 1
      },
      "data": [
        {}
      ],
      "grouped": {},
      "tools": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | object | Tool counts by category. |
| `count.total` | number | Total number of tools. |
| `data` | array<object> | Tool records returned by Mona. |
| `grouped` | object | Tools grouped by category. |
| `tools` | array<string> | Tool names returned by Mona. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /database/getAllTools` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-tools.md) for the provider-specific parameters and requirements.

