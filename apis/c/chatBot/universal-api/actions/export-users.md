# ChatBot: Export Users

Exports user records from ChatBot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/export-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/export-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/export-users/run', {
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
      "status": {},
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | object | Export request status payload returned by ChatBot. |
| `timestamp` | date | Timestamp returned by ChatBot for the export request. |

## Native endpoint

Through the native ChatBot API, this operation is `POST /users/export` (base URL `https://api.chatbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-users.md) for the provider-specific parameters and requirements.

