# Smartcat: List Templates

Retrieves templates available in the Smartcat workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/list-templates/run', {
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
      "templates": [
        {
          "id": "string",
          "name": "Ava Chen"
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
| `templates` | array<object> | Templates available in the workspace. |
| `templates[].id` | string | Template ID from the official Smartcat template list model. |
| `templates[].name` | string | Template name from the official Smartcat template list model. |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/template` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

