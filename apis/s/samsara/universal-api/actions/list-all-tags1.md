# Samsara: List Tags



```
POST https://connect.mindcloud.co/v2/universal/apps/samsara/actions/list-all-tags1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Samsara `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samsara/actions/list-all-tags1/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/samsara/actions/list-all-tags1/run', {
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
      "externalIds": {
        "samsara": {
          "name": "Ava Chen"
        }
      },
      "id": "string",
      "name": "Ava Chen",
      "parentTag": {
        "id": "string",
        "name": "Ava Chen"
      },
      "parentTagId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalIds.samsara.name` | string |  |
| `id` | string |  |
| `name` | string |  |
| `parentTag.id` | string |  |
| `parentTag.name` | string |  |
| `parentTagId` | string |  |

## Native endpoint

Through the native Samsara API, this operation is `GET tags` (base URL `https://api.samsara.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-tags1.md) for the provider-specific parameters and requirements.

