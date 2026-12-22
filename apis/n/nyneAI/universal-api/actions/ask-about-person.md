# Nyne AI: Ask About Person

Retrieves answers about a person from Nyne AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/ask-about-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyne AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/ask-about-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/ask-about-person/run', {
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
      "answer": "string",
      "created_on": "2026-05-07T12:00:00.000Z",
      "data": {},
      "message": "string",
      "request_id": "string",
      "status": "string",
      "success": true,
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string | Answer text when returned synchronously. |
| `created_on` | date | Job creation timestamp. |
| `data` | object | Provider response payload. |
| `message` | string | Provider status message. |
| `request_id` | string | Nyne request identifier. |
| `status` | string | Processing status. |
| `success` | boolean | Whether the request completed or was accepted. |
| `timestamp` | date | Response timestamp. |

## Native endpoint

Through the native Nyne AI API, this operation is `POST /person/ask` (base URL `https://api.nyne.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ask-about-person.md) for the provider-specific parameters and requirements.

