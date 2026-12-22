# Understory: List Marketing Consents

Retrieves marketing consents from Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-marketing-consents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-marketing-consents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-marketing-consents/run', {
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
      "items": [
        {
          "company_id": "string",
          "email": "ava@example.com",
          "full_name": "Ava Chen",
          "source": "string"
        }
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].company_id` | string |  |
| `items[].email` | string |  |
| `items[].full_name` | string |  |
| `items[].source` | string |  |
| `next` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/marketing-consents` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-marketing-consents.md) for the provider-specific parameters and requirements.

