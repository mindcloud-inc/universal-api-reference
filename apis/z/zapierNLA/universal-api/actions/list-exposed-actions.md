# Zapier NLA: List Exposed Actions



```
POST https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-exposed-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zapier NLA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-exposed-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-exposed-actions/run', {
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
      "configuration_link": "https://example.com",
      "description": "string",
      "id": "string",
      "operation_id": "string",
      "params": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuration_link` | string |  |
| `description` | string |  |
| `id` | string |  |
| `operation_id` | string |  |
| `params` | object |  |
| `results` | array<object> |  |

## Native endpoint

Through the native Zapier NLA API, this operation is `GET /api/v1/exposed/` (base URL `https://actions.zapier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-exposed-actions.md) for the provider-specific parameters and requirements.

