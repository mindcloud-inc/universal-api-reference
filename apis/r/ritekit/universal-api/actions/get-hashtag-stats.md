# Ritekit: Get Hashtag Stats

Retrieves real-time stats for Ritekit hashtags.

```
POST https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-hashtag-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ritekit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-hashtag-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-hashtag-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags` | string | yes | Comma-separated hashtags to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "color": [
        "string"
      ],
      "hashtags": [
        "string"
      ],
      "message": "string",
      "result": true,
      "stats": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `color` | array<string> |  |
| `hashtags` | array<string> |  |
| `message` | string |  |
| `result` | boolean |  |
| `stats` | array<object> |  |

## Native endpoint

Through the native Ritekit API, this operation is `GET /v1/stats/multiple-hashtags` (base URL `https://api.ritekit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hashtag-stats.md) for the provider-specific parameters and requirements.

