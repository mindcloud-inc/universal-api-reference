# Flow App: List Registrants



```
POST https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-registrants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-registrants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-registrants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionToken` | string | yes | The event session token whose registrants you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "camEnabled": 1,
      "email": "ava@example.com",
      "entryTime": "string",
      "eventSessionID": 1,
      "exitTime": "string",
      "firstName": "Ava",
      "lastName": "Chen",
      "location": "string",
      "micEnabled": 1,
      "phone": "string",
      "role": 1,
      "screenSharingEnabled": 1,
      "token": "string",
      "userID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `camEnabled` | number |  |
| `email` | string |  |
| `entryTime` | string |  |
| `eventSessionID` | number |  |
| `exitTime` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `location` | string |  |
| `micEnabled` | number |  |
| `phone` | string |  |
| `role` | number |  |
| `screenSharingEnabled` | number |  |
| `token` | string |  |
| `userID` | number |  |

## Native endpoint

Through the native Flow App API, this operation is `GET /reports/events/sessions/registrants/:sessionToken` (base URL `https://prod.flowapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-registrants.md) for the provider-specific parameters and requirements.

