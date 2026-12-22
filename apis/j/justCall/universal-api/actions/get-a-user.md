# JustCall: Get a User

Retrieves a user from JustCall.

```
POST https://connect.mindcloud.co/v2/universal/apps/justCall/actions/get-a-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JustCall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/justCall/actions/get-a-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/justCall/actions/get-a-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | number | yes | The JustCall user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "extension": 1,
      "groups": [
        "string"
      ],
      "id": 1,
      "lastLoginTimestamp": "string",
      "name": "Ava Chen",
      "onCall": "string",
      "ownedNumbers": [
        "string"
      ],
      "role": "string",
      "sharedNumbers": [
        "string"
      ],
      "timezone": "string",
      "unavailabilityReason": "string",
      "workingHoursType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `extension` | number |  |
| `groups` | array<string> |  |
| `id` | number |  |
| `lastLoginTimestamp` | string |  |
| `name` | string |  |
| `onCall` | string |  |
| `ownedNumbers` | array<string> |  |
| `role` | string |  |
| `sharedNumbers` | array<string> |  |
| `timezone` | string |  |
| `unavailabilityReason` | string |  |
| `workingHoursType` | string |  |

## Native endpoint

Through the native JustCall API, this operation is `GET /v2.1/users/:id` (base URL `https://api.justcall.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-user.md) for the provider-specific parameters and requirements.

