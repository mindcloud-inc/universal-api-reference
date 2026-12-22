# Ice and Fire (Game of Thrones): Get Book



```
POST https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ice and Fire (Game of Thrones) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookId` | number | yes | The numeric ID of the book to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": [
        "string"
      ],
      "characters": [
        "string"
      ],
      "country": "string",
      "isbn": "string",
      "mediaType": "string",
      "name": "Ava Chen",
      "numberOfPages": 1,
      "povCharacters": [
        "string"
      ],
      "publisher": "string",
      "released": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors` | array<string> |  |
| `characters` | array<string> |  |
| `country` | string |  |
| `isbn` | string |  |
| `mediaType` | string |  |
| `name` | string |  |
| `numberOfPages` | number |  |
| `povCharacters` | array<string> |  |
| `publisher` | string |  |
| `released` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Ice and Fire (Game of Thrones) API, this operation is `GET /books/:bookId` (base URL `https://anapioficeandfire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-book.md) for the provider-specific parameters and requirements.

