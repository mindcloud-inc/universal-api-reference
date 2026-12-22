# Bookvault: List Roles

Retrieves active roles from your Bookvault account.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-roles/run', {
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
      "Admin": true,
      "Payments": true,
      "PlaceOrders": true,
      "Reporting": true,
      "RoleID": 1,
      "RoleName": "Ava Chen",
      "ViewOrders": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Admin` | boolean |  |
| `Payments` | boolean |  |
| `PlaceOrders` | boolean |  |
| `Reporting` | boolean |  |
| `RoleID` | number |  |
| `RoleName` | string |  |
| `ViewOrders` | boolean |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Roles` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-roles.md) for the provider-specific parameters and requirements.

