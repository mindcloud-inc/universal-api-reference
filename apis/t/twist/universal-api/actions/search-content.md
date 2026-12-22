# Twist: Search Content

Finds threads and messages in Twist by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/twist/actions/search-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/search-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/search-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursorMark` | string | no | Token used for pagination. |
| `limit` | number | no | Limits the number of results returned. |
| `query` | string | yes | The full-text query to search for. |
| `title` | string | no | Filter by thread or conversation title. |
| `type` | string | no | Filter by object type: threads, messages, or all. |
| `workspaceId` | number | yes | The workspace to search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversationId": 1,
      "id": "string",
      "messageId": 1,
      "snippet": "string",
      "snippetCreatorId": 1,
      "snippetLastUpdatedTs": 1,
      "title": "string",
      "type": "string",
      "userIds": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversationId` | number |  |
| `id` | string |  |
| `messageId` | number |  |
| `snippet` | string |  |
| `snippetCreatorId` | number |  |
| `snippetLastUpdatedTs` | number |  |
| `title` | string |  |
| `type` | string |  |
| `userIds[]` | number |  |

## Native endpoint

Through the native Twist API, this operation is `GET /search` (base URL `https://api.twist.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-content.md) for the provider-specific parameters and requirements.

