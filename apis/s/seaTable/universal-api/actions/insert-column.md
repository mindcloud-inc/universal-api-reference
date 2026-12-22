# SeaTable: Insert Column

Creates a column in a SeaTable base.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/insert-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/insert-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/insert-column/run', {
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
      "draggable": true,
      "editable": true,
      "key": "string",
      "name": "Ava Chen",
      "resizable": true,
      "type": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `draggable` | boolean |  |
| `editable` | boolean |  |
| `key` | string |  |
| `name` | string |  |
| `resizable` | boolean |  |
| `type` | string |  |
| `width` | number |  |

## Native endpoint

Through the native SeaTable API, this operation is `POST /api-gateway/api/v2/dtables/:base_uuid/columns/` (base URL `https://cloud.seatable.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insert-column.md) for the provider-specific parameters and requirements.

