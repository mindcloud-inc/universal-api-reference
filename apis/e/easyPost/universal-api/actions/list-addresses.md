# EasyPost: List Addresses

Retrieves a list of addresses from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-addresses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/list-addresses/run', {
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
      "city": "string",
      "company": "string",
      "country": "string",
      "email": "ava@example.com",
      "id": "string",
      "mode": "string",
      "name": "Ava Chen",
      "object": "string",
      "phone": "string",
      "state": "string",
      "street1": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | City. |
| `company` | string | Company name. |
| `country` | string | Country. |
| `email` | string | Email address. |
| `id` | string | EasyPost Address ID. |
| `mode` | string | EasyPost mode. |
| `name` | string | Recipient or sender name. |
| `object` | string | EasyPost object type. |
| `phone` | string | Phone number. |
| `state` | string | State. |
| `street1` | string | Street address. |
| `zip` | string | Postal code. |

## Native endpoint

Through the native EasyPost API, this operation is `GET /addresses` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-addresses.md) for the provider-specific parameters and requirements.

