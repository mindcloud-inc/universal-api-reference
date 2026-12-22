# Revel Digital: List Device Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-device-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-device-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-device-groups/run', {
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
      "children": [
        {}
      ],
      "count": 1,
      "family": 1,
      "id": "string",
      "level": 1,
      "name": "Ava Chen",
      "organization_count": 1,
      "parent_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | array<object> |  |
| `count` | number |  |
| `family` | number |  |
| `id` | string |  |
| `level` | number |  |
| `name` | string |  |
| `organization_count` | number |  |
| `parent_id` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /devices/groups` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-device-groups.md) for the provider-specific parameters and requirements.

