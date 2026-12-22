# Launch Library 2: List Launcher Configurations



```
POST https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-launcher-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch Library 2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-launcher-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-launcher-configurations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "active": true,
      "full_name": "Ava Chen",
      "id": 1,
      "manufacturer": {
        "name": "Ava Chen"
      },
      "name": "Ava Chen",
      "response_mode": "string",
      "reusable": true,
      "url": "https://example.com",
      "variant": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `full_name` | string |  |
| `id` | number |  |
| `manufacturer.name` | string |  |
| `name` | string |  |
| `response_mode` | string |  |
| `reusable` | boolean |  |
| `url` | string |  |
| `variant` | string |  |

## Native endpoint

Through the native Launch Library 2 API, this operation is `GET launcher_configurations/` (base URL `https://ll.thespacedevs.com/2.3.0/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-launcher-configurations.md) for the provider-specific parameters and requirements.

