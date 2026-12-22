# Moderation API: Get Queue Statistics

Retrieves review queue statistics from Moderation API.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-queue-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The queue ID |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `withinDays` | string | no | Number of days to analyze statistics for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionStats": [
        {}
      ],
      "reviewStats": {},
      "topReviewers": [
        {}
      ],
      "trends": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionStats` | array<object> |  |
| `reviewStats` | object |  |
| `topReviewers` | array<object> | List of top reviewers and their statistics |
| `trends` | object |  |

## Native endpoint

Through the native Moderation API API, this operation is `GET /queue/:id/stats` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue-statistics.md) for the provider-specific parameters and requirements.

