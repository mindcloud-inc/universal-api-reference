# JigsawStack: Detect Objects



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-objects/run', {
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
      "_usage": {},
      "annotated_image": "string",
      "gui_elements": [
        {}
      ],
      "log_id": "string",
      "objects": [
        {}
      ],
      "success": true,
      "tags": [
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
| `_usage` | object |  |
| `annotated_image` | string |  |
| `gui_elements` | array<object> |  |
| `log_id` | string |  |
| `objects` | array<object> |  |
| `success` | boolean |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native JigsawStack API, this operation is `POST /v1/object_detection` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-objects.md) for the provider-specific parameters and requirements.

