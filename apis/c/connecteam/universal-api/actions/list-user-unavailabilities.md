# Connecteam: List User Unavailabilities

Retrieve a list of user unavailabilities, approved time-off requests and assigned shifts

```
POST https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-unavailabilities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Connecteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-unavailabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1,
    "startTime": 1,
    "endTime": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-user-unavailabilities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1,
      "startTime": 1,
      "endTime": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes |  |
| `startTime` | number | yes |  |
| `endTime` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "userUnavailabilities": [
          "string"
        ]
      },
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.userUnavailabilities` | array |  |
| `requestId` | string |  |

## Native endpoint

Through the native Connecteam API, this operation is `GET /scheduler/v1/schedulers/user-unavailability` (base URL `https://api.connecteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-unavailabilities.md) for the provider-specific parameters and requirements.

