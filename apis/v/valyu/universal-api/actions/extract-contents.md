# Valyu: Extract Contents



```
POST https://connect.mindcloud.co/v2/universal/apps/valyu/actions/extract-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Valyu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/extract-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urls[]": "Add one or more HTTPS URLs"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/valyu/actions/extract-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urls[]": "Add one or more HTTPS URLs"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urls[]` | array<string> | yes | URLs to extract content from. Example: `Add one or more HTTPS URLs`. |
| `response_length` | string | no | Maximum character length of extracted content per URL. Example: `short, medium, large, max, or a number`. |
| `extract_effort` | string | no | Controls how pages are rendered for extraction. |
| `summary` | string | no | Optional AI-powered content processing mode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "dataType": "string",
      "description": "string",
      "id": "string",
      "imageUrl": {},
      "length": 1,
      "price": 1,
      "publicationDate": "2026-05-07T12:00:00.000Z",
      "source": "string",
      "sourceType": "string",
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
| `content` | string |  |
| `dataType` | string |  |
| `description` | string |  |
| `id` | string |  |
| `imageUrl` | object |  |
| `length` | number |  |
| `price` | number |  |
| `publicationDate` | date |  |
| `source` | string |  |
| `sourceType` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Valyu API, this operation is `POST /contents` (base URL `https://api.valyu.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-contents.md) for the provider-specific parameters and requirements.

