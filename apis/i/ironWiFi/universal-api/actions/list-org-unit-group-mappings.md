# IronWiFi: List Org Unit Group Mappings

Retrieves organization unit group mappings from IronWiFi.

```
POST https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-org-unit-group-mappings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IronWiFi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-org-unit-group-mappings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-org-unit-group-mappings/run', {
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
      "embedded": {},
      "pageSize": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `embedded` | object | HAL embedded collection payload containing organization unit to group mapping records. |
| `pageSize` | number | Number of mapping records returned per page. |

## Native endpoint

Through the native IronWiFi API, this operation is `GET /org-units-groups` (base URL `https://console.ironwifi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-org-unit-group-mappings.md) for the provider-specific parameters and requirements.

