# GoT Quotes: Get Random Quotes by Character



```
POST https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/get-random-quotes-by-character/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoT Quotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/get-random-quotes-by-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "character": "string",
    "count": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTQuotes/actions/get-random-quotes-by-character/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "character": "string",
      "count": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `character` | string | yes |  |
| `count` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "character": {
            "house": {
              "name": "Ava Chen",
              "slug": "string"
            },
            "name": "Ava Chen",
            "slug": "string"
          },
          "sentence": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> |  |
| `[].character` | object |  |
| `[].character.house` | object |  |
| `[].character.house.name` | string |  |
| `[].character.house.slug` | string |  |
| `[].character.name` | string |  |
| `[].character.slug` | string |  |
| `[].sentence` | string |  |

## Native endpoint

Through the native GoT Quotes API, this operation is `GET /v1/author/:character/:count` (base URL `https://api.gameofthronesquotes.xyz`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-quotes-by-character.md) for the provider-specific parameters and requirements.

