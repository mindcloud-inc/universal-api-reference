# Alltius: Rate Response

Updates feedback for an Alltius assistant response.

```
POST https://connect.mindcloud.co/v2/universal/apps/alltius/actions/rate-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alltius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alltius/actions/rate-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": "69d8f8f9d221c6bbc7c37d70",
    "rating": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alltius/actions/rate-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postId": "69d8f8f9d221c6bbc7c37d70",
      "rating": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postId` | string | yes | Example: `69d8f8f9d221c6bbc7c37d70`. |
| `rating` | number | yes | Use 1 for thumbs up or -1 for thumbs down. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the rating update succeeded. |

## Native endpoint

Through the native Alltius API, this operation is `PUT /v1/chat/rating` (base URL `https://app.alltius.ai/api/platform`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rate-response.md) for the provider-specific parameters and requirements.

