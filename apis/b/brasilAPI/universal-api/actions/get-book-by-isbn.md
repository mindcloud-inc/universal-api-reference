# Brasil API: Get Book by ISBN

Retrieves book details from Brasil API by ISBN.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-book-by-isbn/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-book-by-isbn/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "isbn": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-book-by-isbn/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "isbn": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isbn` | string | yes | The ISBN code to look up. |
| `providers` | string | no | Optional comma-separated ISBN providers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": [
        "string"
      ],
      "cover_url": "https://example.com",
      "dimensions": {},
      "format": "string",
      "isbn": "string",
      "location": "string",
      "page_count": 1,
      "provider": "string",
      "publisher": "string",
      "retail_price": {},
      "subjects": [
        "string"
      ],
      "subtitle": "string",
      "synopsis": "string",
      "title": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors` | array<string> |  |
| `cover_url` | string |  |
| `dimensions` | object |  |
| `format` | string |  |
| `isbn` | string |  |
| `location` | string |  |
| `page_count` | number |  |
| `provider` | string |  |
| `publisher` | string |  |
| `retail_price` | object |  |
| `subjects` | array<string> |  |
| `subtitle` | string |  |
| `synopsis` | string |  |
| `title` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /isbn/v1/{isbn}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-book-by-isbn.md) for the provider-specific parameters and requirements.

