# Rulebricks: List Contexts

Retrieves contexts from Rulebricks.

```
POST https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-contexts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rulebricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-contexts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-contexts/run', {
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
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "schema": {},
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Context description |
| `id` | string | Context ID |
| `name` | string | Context name |
| `schema` | object | Context schema object |
| `slug` | string | Context slug |

## Native endpoint

Through the native Rulebricks API, this operation is `GET /admin/contexts` (base URL `https://rulebricks.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contexts.md) for the provider-specific parameters and requirements.

