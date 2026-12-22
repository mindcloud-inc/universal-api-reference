# Prembly: List Check Types by Country

Retrieves check types by country from Prembly.

```
POST https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-check-types-by-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prembly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-check-types-by-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/list-check-types-by-country/run', {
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
      "cost": 1,
      "country": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "turnaround_time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | number |  |
| `country` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `turnaround_time` | string |  |

## Native endpoint

Through the native Prembly API, this operation is `GET /api/v1/api/bgc/country/check-types/` (base URL `https://api.prembly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-check-types-by-country.md) for the provider-specific parameters and requirements.

