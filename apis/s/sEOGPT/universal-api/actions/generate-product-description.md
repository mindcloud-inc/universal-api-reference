# SEO GPT: Generate Product Description



```
POST https://connect.mindcloud.co/v2/universal/apps/sEOGPT/actions/generate-product-description/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SEO GPT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOGPT/actions/generate-product-description/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "kw": "best running shoes"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sEOGPT/actions/generate-product-description/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "kw": "best running shoes"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `kw` | string | yes | Keyword or phrase to use for the generated copy. Example: `best running shoes`. |
| `web` | string | no | Optional page URL to analyze before generating the copy. Example: `https://example.com/products/running-shoes`. |
| `brand` | string | no | Optional brand name to include in the generated copy. Example: `Example Brand`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Generated SEO GPT copy returned as plain text. |

## Native endpoint

Through the native SEO GPT API, this operation is `GET /gpt-get-chrome.php` (base URL `https://ai.seovendor.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-product-description.md) for the provider-specific parameters and requirements.

