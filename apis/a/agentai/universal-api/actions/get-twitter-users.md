# Agent.ai: Get Twitter Users

Finds Twitter user profiles in Agent.ai by keywords.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-twitter-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-twitter-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords": "string",
    "numUsers": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-twitter-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keywords": "string",
      "numUsers": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keywords` | string | yes | Keywords to find relevant Twitter users. |
| `numUsers` | number | yes | Number of user profiles to retrieve. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": [
        "string"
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
| `response` | array<string> |  |
| `status` | number |  |

## Native endpoint

Through the native Agent.ai API, this operation is `POST /action/get_twitter_users` (base URL `https://api-lr.agent.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-twitter-users.md) for the provider-specific parameters and requirements.

