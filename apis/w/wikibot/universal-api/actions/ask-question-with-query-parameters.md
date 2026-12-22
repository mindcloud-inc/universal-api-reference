# Wikibot: Ask Question With Query Parameters

Retrieves a bot answer from Wikibot with query parameters.

```
POST https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/ask-question-with-query-parameters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wikibot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/ask-question-with-query-parameters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "customer-123",
    "query": "How do I update my billing details?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/ask-question-with-query-parameters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "customer-123",
      "query": "How do I update my billing details?"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | External identifier for the customer chat. Example: `customer-123`. |
| `query` | string | yes | Question or message to send to Wikibot. Example: `How do I update my billing details?`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | list | no | Answer formatting mode. One of: `0`, `1`. Example: `links`. |
| `msgId` | string | no | Message identifier. Example: `msg-67890`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": 1,
      "answer": "string",
      "botId": "string",
      "chatId": "string",
      "msgId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | number | Agent identifier. |
| `answer` | string | Answer returned by Wikibot. |
| `botId` | string | Bot identifier. |
| `chatId` | string | External customer chat identifier. |
| `msgId` | string | Message identifier. |
| `type` | string | Response type, for example SUCCESS. |

## Native endpoint

Through the native Wikibot API, this operation is `GET /bot/ask` (base URL `https://api.wikibot.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ask-question-with-query-parameters.md) for the provider-specific parameters and requirements.

