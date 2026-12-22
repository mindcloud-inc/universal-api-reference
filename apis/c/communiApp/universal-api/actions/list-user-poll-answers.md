# Communi App: List User Poll Answers



```
POST https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-user-poll-answers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Communi App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-user-poll-answers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-user-poll-answers/run', {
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
| `poll` | number | no |  |
| `user` | number | no |  |
| `answerId` | number | no |  |
| `isSelected` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_loadStatus": 1,
      "_rls": 1,
      "createdOn": "string",
      "id": "string",
      "poll": 1,
      "pollAnswer": 1,
      "updatedOn": "string",
      "user": 1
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
| `createdOn` | string |  |
| `id` | string |  |
| `poll` | number |  |
| `pollAnswer` | number |  |
| `updatedOn` | string |  |
| `user` | number |  |

## Native endpoint

Through the native Communi App API, this operation is `GET /rest/userPollAnswer` (base URL `https://api.communiapp.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-poll-answers.md) for the provider-specific parameters and requirements.

