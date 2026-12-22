# Vectara: List Rerankers

Retrieves the available rerankers from Vectara.

```
POST https://connect.mindcloud.co/v2/universal/apps/vectara/actions/list-rerankers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectara/actions/list-rerankers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectara/actions/list-rerankers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Regex filter against reranker names and descriptions. |
| `limit` | number | no | Maximum number of rerankers to return. |
| `pageKey` | string | no | Cursor for the next page of rerankers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metadata": {},
      "rerankers": [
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
| `metadata` | object | Pagination metadata for the list response. |
| `rerankers` | array<object> | List of rerankers. |

## Native endpoint

Through the native Vectara API, this operation is `GET /v2/rerankers` (base URL `https://api.vectara.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rerankers.md) for the provider-specific parameters and requirements.

