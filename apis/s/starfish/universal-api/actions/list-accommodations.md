# Starfish: List Accommodations

Retrieves a list of accommodations from Starfish.

```
POST https://connect.mindcloud.co/v2/universal/apps/starfish/actions/list-accommodations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starfish `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starfish/actions/list-accommodations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starfish/actions/list-accommodations/run', {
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
      "accommodationId": 1,
      "accommodationUid": "string",
      "adminId": 1,
      "arrangements": [
        {}
      ],
      "description": "string",
      "id": 1,
      "labels": [
        {}
      ],
      "media": [
        {}
      ],
      "meta": {},
      "name": "Ava Chen",
      "rank": 1,
      "services": [
        {}
      ],
      "status": "string",
      "translations": [
        {}
      ],
      "type": "string",
      "vatProcent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accommodationId` | number |  |
| `accommodationUid` | string |  |
| `adminId` | number |  |
| `arrangements` | array<object> |  |
| `description` | string |  |
| `id` | number |  |
| `labels` | array<object> |  |
| `media` | array<object> |  |
| `meta` | object |  |
| `name` | string |  |
| `rank` | number |  |
| `services` | array<object> |  |
| `status` | string |  |
| `translations` | array<object> |  |
| `type` | string |  |
| `vatProcent` | number |  |

## Native endpoint

Through the native Starfish API, this operation is `GET /accommodations` (base URL `https://api.camping.care/v21`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-accommodations.md) for the provider-specific parameters and requirements.

