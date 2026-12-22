# SmartRoutes: List Vehicles



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-vehicles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-vehicles/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-vehicles/run', {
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
      "availability": "string",
      "capacities": [
        {}
      ],
      "created": "2026-05-07T12:00:00.000Z",
      "endLocation": "string",
      "id": 1,
      "name": "Ava Chen",
      "shift": [
        {}
      ],
      "skills": [
        "string"
      ],
      "startLocation": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the vehicle is active. |
| `availability` | string | Vehicle availability mode. |
| `capacities` | array<object> | Vehicle capacities. |
| `created` | date | Vehicle creation timestamp. |
| `endLocation` | string | Vehicle end location type. |
| `id` | number | SmartRoutes vehicle identifier. |
| `name` | string | Vehicle name. |
| `shift` | array<object> | Vehicle shift settings. |
| `skills` | array<string> | Vehicle skills. |
| `startLocation` | string | Vehicle start location type. |
| `updated` | date | Vehicle updated timestamp. |

## Native endpoint

Through the native SmartRoutes API, this operation is `GET /vehicles` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vehicles.md) for the provider-specific parameters and requirements.

