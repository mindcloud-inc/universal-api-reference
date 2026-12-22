# Typebot: List Results



```
POST https://connect.mindcloud.co/v2/universal/apps/typebot/actions/list-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typebot/actions/list-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typebotId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typebot/actions/list-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typebotId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typebotId` | string | yes | The Typebot ID. |
| `timeFilter` | string | no | Time range filter. |
| `timeZone` | string | no | Time zone for the time filter. |
| `limit` | number | no | Maximum number of results to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | number | no | Cursor for the next results page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {
          "attachedFileUrls": [
            "https://example.com"
          ],
          "blockId": "string",
          "content": "string"
        }
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "hasStarted": true,
      "id": "string",
      "isArchived": true,
      "isCompleted": true,
      "lastChatSessionId": "string",
      "typebotId": "string",
      "variables": [
        {
          "id": "string",
          "isSessionVariable": true,
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers[].attachedFileUrls` | array<string> |  |
| `answers[].blockId` | string |  |
| `answers[].content` | string |  |
| `createdAt` | date |  |
| `hasStarted` | boolean |  |
| `id` | string |  |
| `isArchived` | boolean |  |
| `isCompleted` | boolean |  |
| `lastChatSessionId` | string |  |
| `typebotId` | string |  |
| `variables[].id` | string |  |
| `variables[].isSessionVariable` | boolean |  |
| `variables[].name` | string |  |

## Native endpoint

Through the native Typebot API, this operation is `GET /v1/typebots/:typebotId/results` (base URL `https://app.typebot.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-results.md) for the provider-specific parameters and requirements.

