# Workiz: List Time Offs by User

Finds time off entries in Workiz by user name.

```
POST https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-time-offs-by-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workiz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-time-offs-by-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workiz/actions/list-time-offs-by-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userName` | string | yes | The user's name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "string",
      "start": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | string |  |
| `start` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native Workiz API, this operation is `GET /TimeOff/get/:USER_NAME` (base URL `https://api.workiz.com/api/v1/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-offs-by-user.md) for the provider-specific parameters and requirements.

