# TravelPerk: List SCIM Users

Retrieves SCIM users from TravelPerk.

```
POST https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/list-scim-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TravelPerk `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/list-scim-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/list-scim-users/run', {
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
      "itemsPerPage": 1,
      "Resources": [
        {}
      ],
      "schemas": [
        "string"
      ],
      "startIndex": 1,
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemsPerPage` | number |  |
| `Resources` | array<object> |  |
| `schemas` | array<string> |  |
| `startIndex` | number |  |
| `totalResults` | number |  |

## Native endpoint

Through the native TravelPerk API, this operation is `GET https://app.sandbox-travelperk.com/api/v2/scim/Users` (base URL `https://api.sandbox-travelperk.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-scim-users.md) for the provider-specific parameters and requirements.

