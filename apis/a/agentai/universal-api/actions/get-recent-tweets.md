# Agent.ai: Get Recent Tweets

Retrieves recent tweets from Agent.ai by Twitter handle.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-recent-tweets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-recent-tweets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileHandle": "string",
    "recentTweetsCount": "10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-recent-tweets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileHandle": "string",
      "recentTweetsCount": "10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileHandle` | string | yes | Twitter handle to fetch recent tweets from. |
| `recentTweetsCount` | string | yes | Number of recent tweets to fetch. Default: `10`. |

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
| `response` | array<object> | Recent tweets from the specified handle. |
| `status` | number | HTTP status code of the action response. |

## Native endpoint

Through the native Agent.ai API, this operation is `POST /action/get_recent_tweets` (base URL `https://api-lr.agent.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recent-tweets.md) for the provider-specific parameters and requirements.

