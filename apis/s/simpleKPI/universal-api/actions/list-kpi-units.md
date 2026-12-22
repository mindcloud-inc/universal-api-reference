# SimpleKPI: List KPI Units

Retrieves KPI unit records from SimpleKPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleKPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-units/run', {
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
      "created_at": "string",
      "display_format": "string",
      "entry_format": "string",
      "id": 1,
      "is_percentage": true,
      "name": "Ava Chen",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `display_format` | string |  |
| `entry_format` | string |  |
| `id` | number |  |
| `is_percentage` | boolean |  |
| `name` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native SimpleKPI API, this operation is `GET kpiunits` (base URL `https://{{credentials.subdomain}}.simplekpi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-kpi-units.md) for the provider-specific parameters and requirements.

