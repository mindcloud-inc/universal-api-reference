# Moderation API: Get Embedding Status

Retrieves wordlist embedding status from Moderation API.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-embedding-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-embedding-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-embedding-status/run', {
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
| `id` | string | yes | ID of the wordlist to check embedding status for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "progress": 1,
      "remainingWords": 1,
      "totalWords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `progress` | number | Percentage of words that have been embedded (0-100) |
| `remainingWords` | number | Number of words still waiting to be embedded |
| `totalWords` | number | Total number of words in the wordlist |

## Native endpoint

Through the native Moderation API API, this operation is `GET /wordlist/:id/embedding-status` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-embedding-status.md) for the provider-specific parameters and requirements.

