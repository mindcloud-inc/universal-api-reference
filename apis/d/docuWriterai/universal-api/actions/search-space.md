# DocuWriter.ai: Search Space



```
POST https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/search-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuWriter.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/search-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string",
    "space": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuWriterai/actions/search-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string",
      "space": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `highlight` | boolean | no | Whether to wrap matched terms in mark tags. Default: `true`. |
| `page` | number | no | Page number for paginated results. Default: `1`. |
| `perPage` | number | no | Number of results per page. Default: `20`. |
| `query` | string | yes | Search keyword or phrase. |
| `space` | string | yes | Space ID or slug to search within. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "query": "string",
      "results": [
        {}
      ],
      "space": {},
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `query` | string | Query string echoed by DocuWriter. |
| `results` | array<object> | Matched search results. |
| `space` | object | Space metadata for the searched space. |
| `total` | number | Total number of matching results. |

## Native endpoint

Through the native DocuWriter.ai API, this operation is `POST /api/spaces/{{space}}/search` (base URL `https://app.docuwriter.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-space.md) for the provider-specific parameters and requirements.

