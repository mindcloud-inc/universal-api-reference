# Anthropic: List Message Batches

Retrieves message batches from the Anthropic account.

```
POST https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/list-message-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anthropic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/list-message-batches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/list-message-batches/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `beforeId` | string | no | Return results before this message batch ID. |
| `afterId` | string | no | Return results after this message batch ID. |
| `limit` | number | no | Number of items to return per page. Example: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "firstId": "string",
      "hasMore": true,
      "lastId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `firstId` | string |  |
| `hasMore` | boolean |  |
| `lastId` | string |  |

## Native endpoint

Through the native Anthropic API, this operation is `GET /v1/messages/batches` (base URL `https://api.anthropic.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-message-batches.md) for the provider-specific parameters and requirements.

