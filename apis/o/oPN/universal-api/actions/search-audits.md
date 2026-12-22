# OPN: Search Audits

Finds audit records in OPN by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-audits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-audits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/search-audits/run', {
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
      "actor_email": "ava@example.com",
      "auditable_type": "string",
      "auditable_uid": "string",
      "created_at": "string",
      "description": "string",
      "id": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actor_email` | string |  |
| `auditable_type` | string |  |
| `auditable_uid` | string |  |
| `created_at` | string |  |
| `description` | string |  |
| `id` | string |  |
| `object` | string |  |

## Native endpoint

Through the native OPN API, this operation is `GET /audits/search` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-audits.md) for the provider-specific parameters and requirements.

