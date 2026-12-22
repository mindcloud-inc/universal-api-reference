# Postmaster+: Retrieve IPs

Retrieves IP records from the Postmaster+ API.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-i-ps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmaster+ `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-i-ps/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-i-ps/run', {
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
      "createdAt": "string",
      "description": "string",
      "id": "string",
      "updatedAt": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp. |
| `description` | string | IP description. |
| `id` | string | IP ULID. |
| `updatedAt` | string | Update timestamp. |
| `value` | string | IP value. |

## Native endpoint

Through the native Postmaster+ API, this operation is `GET /api/v1/ips` (base URL `https://postmasterplus.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/retrieve-i-ps.md) for the provider-specific parameters and requirements.

