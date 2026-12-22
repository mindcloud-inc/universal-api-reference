# Trackabi: List Clients

Retrieves clients from Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-clients/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-clients/run', {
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
      "": [
        {
          "address": "string",
          "contactPerson": "string",
          "costHourlyRate": 1,
          "currency": "string",
          "email": "ava@example.com",
          "hourlyRate": 1,
          "id": 1,
          "logo": "string",
          "name": "Ava Chen",
          "notes": "string",
          "phone": "string",
          "shortName": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].address` | string |  |
| `[].contactPerson` | string |  |
| `[].costHourlyRate` | number |  |
| `[].currency` | string |  |
| `[].email` | string |  |
| `[].hourlyRate` | number |  |
| `[].id` | number |  |
| `[].logo` | string |  |
| `[].name` | string |  |
| `[].notes` | string |  |
| `[].phone` | string |  |
| `[].shortName` | string |  |

## Native endpoint

Through the native Trackabi API, this operation is `GET /api/v1/clients` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

