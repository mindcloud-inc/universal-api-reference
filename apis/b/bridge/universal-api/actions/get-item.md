# Bridge: Get Item

Retrieves an item from Bridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridge/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridge/actions/get-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userAccessToken": "string",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridge/actions/get-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userAccessToken": "string",
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userAccessToken` | string | yes | Bridge user access token returned by the Authorization token action. |
| `id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTypes": "string",
      "authenticationExpiresAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "lastSuccessfulRefresh": "2026-05-07T12:00:00.000Z",
      "lastTryRefresh": "2026-05-07T12:00:00.000Z",
      "providerId": 1,
      "status": 1,
      "statusCodeDescription": "string",
      "statusCodeInfo": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTypes` | string | Account types synchronized on an item. It impacts the available data and the user experience. |
| `authenticationExpiresAt` | date | Timestamp indicating when the Strong Customer Authentication (SCA) will expire |
| `createdAt` | date | Timestamp recording when the item was created |
| `id` | number | Item's unique identifier |
| `lastSuccessfulRefresh` | date | Timestamp recording when the item was last refreshed in success |
| `lastTryRefresh` | date | Timestamp recording when the item was last refreshed |
| `providerId` | number | Provider's unique identifier |
| `status` | number | Represents the overall state of the connection |
| `statusCodeDescription` | string | Description used in the connect session to guide the user on what they need to do |
| `statusCodeInfo` | string | Details the state of the connection |

## Native endpoint

Through the native Bridge API, this operation is `GET /aggregation/items/:id` (base URL `https://api.bridgeapi.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

