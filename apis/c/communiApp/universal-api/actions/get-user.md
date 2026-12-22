# Communi App: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Communi App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "343753"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "343753"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Default: `343753`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_loadStatus": 1,
      "_rls": 1,
      "avatarCode": "string",
      "careerAspiration": "string",
      "communiApp": 1,
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "lastNameInitial": "Chen",
      "ort": "string",
      "parish": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_loadStatus` | number |  |
| `_rls` | number |  |
| `avatarCode` | string |  |
| `careerAspiration` | string |  |
| `communiApp` | number |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `lastNameInitial` | string |  |
| `ort` | string |  |
| `parish` | string |  |

## Native endpoint

Through the native Communi App API, this operation is `GET /rest/user/:id` (base URL `https://api.communiapp.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

