# Brand.dev: Extract Fonts from Website

Retrieves website font data from Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-fonts-from-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-fonts-from-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-fonts-from-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to extract fonts from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "domain": "string",
      "fonts": [
        [
          {}
        ]
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `domain` | string |  |
| `fonts[]` | array<object> |  |
| `fonts[].fallbacks[]` | array<string> |  |
| `fonts[].font` | string |  |
| `fonts[].numElements` | number |  |
| `fonts[].numWords` | number |  |
| `fonts[].percentElements` | number |  |
| `fonts[].percentWords` | number |  |
| `fonts[].uses[]` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /brand/fonts` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-fonts-from-website.md) for the provider-specific parameters and requirements.

