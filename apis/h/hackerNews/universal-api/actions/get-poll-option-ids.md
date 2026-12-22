# Hacker News: Get Poll Option IDs

Retrieves a poll's option IDs from Hacker News.

```
POST https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-poll-option-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hacker News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-poll-option-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "126809"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-poll-option-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "126809"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric Hacker News item ID. Default: `126809`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": [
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
| `value` | array<number> | Ordered poll option item IDs for a poll. |

## Native endpoint

Through the native Hacker News API, this operation is `GET /item/:id/parts.json` (base URL `https://hacker-news.firebaseio.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-poll-option-ids.md) for the provider-specific parameters and requirements.

