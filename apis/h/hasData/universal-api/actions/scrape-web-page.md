# HasData: Scrape Web Page

Retrieves scraped web page data from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/scrape-web-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/scrape-web-page/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/scrape-web-page/run', {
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
| `extractEmails` | boolean | no | Extract email addresses found on the page. |
| `extractLinks` | boolean | no | Extract links found on the page. |
| `outputFormat[]` | array<string> | no | Formats to include in the response. |
| `proxyCountry` | string | no | ISO alpha-2 country code for the proxy. |
| `proxyType` | string | no | Proxy type to use for the request. |
| `screenshot` | boolean | no | Include a rendered page screenshot. |
| `url` | string | yes | The public page URL to scrape. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "cookies": [
        {}
      ],
      "headers": {},
      "markdown": "string",
      "requestMetadata": {},
      "screenshot": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Raw HTML content. |
| `cookies` | array<object> | Cookies returned by the target page. |
| `headers` | object | Response headers from the target page. |
| `markdown` | string | Markdown extraction. |
| `requestMetadata` | object | Request execution metadata. |
| `screenshot` | string | Screenshot URL when requested. |
| `text` | string | Plain text extraction. |

## Native endpoint

Through the native HasData API, this operation is `POST /scrape/web` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-web-page.md) for the provider-specific parameters and requirements.

