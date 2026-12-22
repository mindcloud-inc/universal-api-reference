# Browserless: Smart Scrape Url

Retrieves structured page data from a URL in Browserless.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserless/actions/smart-scrape-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browserless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/smart-scrape-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserless/actions/smart-scrape-url/run', {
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
| `url` | string | yes | The URL to scrape. Must be an http or https URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formats[]` | array<string> | no | Optional output formats to include in the smart scrape response. |
| `timeout` | number | no | Optional timeout in milliseconds for the smart scrape request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attempted": [
        "string"
      ],
      "content": "string",
      "contentType": "string",
      "headers": {},
      "ok": true,
      "statusCode": 1,
      "strategy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attempted` | array<string> | Ordered list of Browserless strategies attempted for the request. |
| `content` | string | Captured page content returned by Browserless for the requested URL. |
| `contentType` | string | Content type reported for the captured content payload. |
| `headers` | object | Response headers observed by Browserless when fetching the target URL. |
| `ok` | boolean | Whether Browserless successfully completed the smart scrape request. |
| `statusCode` | number | HTTP-style status code returned by Browserless for the scrape result. |
| `strategy` | string | Browserless fetch strategy used to satisfy the smart scrape request. |

## Native endpoint

Through the native Browserless API, this operation is `POST /smart-scrape` (base URL `https://production-sfo.browserless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/smart-scrape-url.md) for the provider-specific parameters and requirements.

