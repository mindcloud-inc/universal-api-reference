# Bedrijfsdata.nl: Lookup Page By URL



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-page-by-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-page-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-page-by-url/run', {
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
| `url` | string | no | URL to analyze with RAG. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articleSource": "string",
      "content": "string",
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "description": "string",
      "lang": "string",
      "monthlyCredits": 1,
      "product": "string",
      "status": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articleSource` | string |  |
| `content` | string |  |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `description` | string |  |
| `lang` | string |  |
| `monthlyCredits` | number |  |
| `product` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /rag_url` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-page-by-url.md) for the provider-specific parameters and requirements.

