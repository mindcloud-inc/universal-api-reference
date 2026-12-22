# FOAAS: List Operations



```
POST https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/list-operations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FOAAS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/list-operations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/list-operations/run', {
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
      "": [
        {
          "fields": [
            {
              "field": "string",
              "name": "Ava Chen"
            }
          ],
          "name": "Ava Chen",
          "url": "https://example.com"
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
| `[]` | array<object> |  |
| `[].fields` | array<object> |  |
| `[].fields[].field` | string |  |
| `[].fields[].name` | string |  |
| `[].name` | string |  |
| `[].url` | string |  |

## Native endpoint

Through the native FOAAS API, this operation is `GET /operations` (base URL `https://foaas.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-operations.md) for the provider-specific parameters and requirements.

