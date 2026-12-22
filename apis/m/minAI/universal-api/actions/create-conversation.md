# 1minAI: Create conversation

Creates a new conversation in 1minAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/minAI/actions/create-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1minAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/create-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "Support assistant thread"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minAI/actions/create-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "Support assistant thread"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Example: `Support assistant thread`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversation": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversation` | object | Created conversation payload. |

## Native endpoint

Through the native 1minAI API, this operation is `POST /api/conversations` (base URL `https://api.1min.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-conversation.md) for the provider-specific parameters and requirements.

