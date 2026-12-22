# Agent.ai: Search Bluesky Posts

Finds Bluesky posts in Agent.ai by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentai/actions/search-bluesky-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/search-bluesky-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "numPosts": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/search-bluesky-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "numPosts": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Text query to search Bluesky posts. |
| `numPosts` | number | yes | Number of Bluesky posts to return. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": [
        {}
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | array<object> | Bluesky post search results. |
| `status` | number | HTTP status code of the action response. |

## Native endpoint

Through the native Agent.ai API, this operation is `POST /action/search_bluesky_posts` (base URL `https://api-lr.agent.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-bluesky-posts.md) for the provider-specific parameters and requirements.

