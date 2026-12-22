# Chat Aid: Get Completion Result

Retrieves a Chat Aid completion result by prompt ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatAid/actions/get-completion-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chat Aid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatAid/actions/get-completion-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "promptId": "65e1c08202791119fbe1d476"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatAid/actions/get-completion-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "promptId": "65e1c08202791119fbe1d476"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `promptId` | string | yes | Unique question identifier returned by Submit Question. Example: `65e1c08202791119fbe1d476`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canPoll": true,
      "response": "string",
      "sources": {
        "formatted": "string",
        "raw": [
          [
            {}
          ]
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canPoll` | boolean |  |
| `response` | string |  |
| `sources.formatted` | string |  |
| `sources.raw[]` | array<object> |  |
| `sources.raw[].name` | string |  |
| `sources.raw[].provider` | string |  |
| `sources.raw[].url` | string |  |

## Native endpoint

Through the native Chat Aid API, this operation is `GET /chat/completions/custom/:promptId` (base URL `https://api.chataid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-completion-result.md) for the provider-specific parameters and requirements.

