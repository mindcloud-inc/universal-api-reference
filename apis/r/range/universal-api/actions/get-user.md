# Range: Get User

Retrieve a user by its Range user ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/get-user/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | no | The Range user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "absenceStatus": 1,
      "createdAt": "string",
      "currentAbsence": {},
      "internalState": {},
      "lastUpdatePublishedAt": "string",
      "orgId": "string",
      "profile": {},
      "settings": {},
      "state": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `absenceStatus` | number |  |
| `createdAt` | string |  |
| `currentAbsence` | object |  |
| `internalState` | object |  |
| `lastUpdatePublishedAt` | string |  |
| `orgId` | string |  |
| `profile` | object |  |
| `settings` | object |  |
| `state` | object |  |
| `userId` | string |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/users/:userId` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

