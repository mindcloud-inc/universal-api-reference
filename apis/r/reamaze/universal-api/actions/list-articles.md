# Reamaze: List Articles



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-articles/run', {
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
| `status` | string | no | `status` with `published`, `draft`, or `internal` will show only Published, Draft, or Internal articles respectively. |
| `published` | string | no | `status` with `published`, `draft`, or `internal` will show only Published, Draft, or Internal articles respectively. |
| `draft` | string | no | `status` with `published`, `draft`, or `internal` will show only Published, Draft, or Internal articles respectively. |
| `internal` | string | no | `status` with `published`, `draft`, or `internal` will show only Published, Draft, or Internal articles respectively. |
| `q` | string | no | `q` with any string will search over articles by keywords. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articles": [
        {}
      ],
      "pageCount": 1,
      "pageSize": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articles` | array<object> |  |
| `pageCount` | number |  |
| `pageSize` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Reamaze API, this operation is `GET /articles` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-articles.md) for the provider-specific parameters and requirements.

