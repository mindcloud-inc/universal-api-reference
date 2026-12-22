# LinkupAPI: Fetch Page

Retrieves a single webpage by URL from LinkupAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/fetch-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkupAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/fetch-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/fetch-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The URL of the webpage to fetch. |
| `renderJs` | boolean | no | Render the page's JavaScript before extracting content. Default: `false`. |
| `extractImages` | boolean | no | Extract images from the fetched page. Default: `false`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeRawHtml` | boolean | no | Include the raw HTML in the response. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "images": [
        [
          {}
        ]
      ],
      "markdown": "string",
      "rawHtml": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images[]` | array<object> | Images extracted from the webpage. |
| `images[].alt` | string | The image alt text when available. |
| `images[].url` | string | The image URL. |
| `markdown` | string | The cleaned markdown version of the fetched webpage. |
| `rawHtml` | string | The raw HTML of the fetched webpage. |

## Native endpoint

Through the native LinkupAPI API, this operation is `POST /fetch` (base URL `https://api.linkup.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-page.md) for the provider-specific parameters and requirements.

