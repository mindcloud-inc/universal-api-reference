# OkoCRM: List fields

Retrieves custom fields from OkoCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OkoCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/list-fields/run', {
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
      "enums": [
        {}
      ],
      "fields_type_id": 1,
      "id": 1,
      "name": "Ava Chen",
      "system": 1,
      "type": "string",
      "var_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enums` | array<object> |  |
| `fields_type_id` | number |  |
| `id` | number |  |
| `name` | string |  |
| `system` | number |  |
| `type` | string |  |
| `var_name` | string |  |

## Native endpoint

Through the native OkoCRM API, this operation is `GET /fields/` (base URL `https://api.okocrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

