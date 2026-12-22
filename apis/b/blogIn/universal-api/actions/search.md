# BlogIn: Search

Finds matching content in BlogIn by search terms.

```
POST https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlogIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "terms": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "terms": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `terms` | string | yes | The search terms to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "date_published": "string",
      "id": 1,
      "resourceType": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `date_published` | string |  |
| `id` | number |  |
| `resourceType` | string |  |
| `title` | string |  |

## Native endpoint

Through the native BlogIn API, this operation is `GET /search` (base URL `https://blogin.co/api/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

