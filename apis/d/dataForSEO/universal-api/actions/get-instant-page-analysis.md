# DataForSEO: Get Instant Page Analysis

Retrieves instant page analysis from DataForSEO.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-instant-page-analysis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForSEO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-instant-page-analysis/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-instant-page-analysis/run', {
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
| `url` | string | yes | URL of the page to analyze. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `enable_javascript` | boolean | no | Enable JavaScript rendering for the page. |
| `custom_js` | string | no | Custom JavaScript code to execute. |
| `custom_user_agent` | string | no | Custom User-Agent header value. |
| `accept_language` | string | no | Language header value for accessing the website. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checks": {},
      "contentEncoding": "string",
      "fetchTime": "string",
      "lastModified": {},
      "mediaType": "string",
      "meta": {},
      "onpageScore": 1,
      "pageTiming": {},
      "relativeUrlLength": 1,
      "resourceType": "string",
      "server": "string",
      "size": 1,
      "statusCode": 1,
      "totalDomSize": 1,
      "url": "https://example.com",
      "urlLength": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checks` | object | Boolean on-page checks reported by the provider. |
| `contentEncoding` | string | Content encoding reported by the provider. |
| `fetchTime` | string | Provider fetch timestamp. |
| `lastModified` | object | Last-modified header details when available. |
| `mediaType` | string | Media type reported by the provider. |
| `meta` | object | Page metadata including title and content metrics. |
| `onpageScore` | number | Overall on-page score returned by DataForSEO. |
| `pageTiming` | object | Timing metrics returned by the on-page analysis. |
| `relativeUrlLength` | number | Relative URL length metric. |
| `resourceType` | string | Detected response resource type. |
| `server` | string | Server header observed during the fetch. |
| `size` | number | Document size in bytes. |
| `statusCode` | number | HTTP status code observed when DataForSEO fetched the page. |
| `totalDomSize` | number | Total DOM size reported for the page. |
| `url` | string | Normalized page URL analyzed by the endpoint. |
| `urlLength` | number | Absolute URL length metric. |

## Native endpoint

Through the native DataForSEO API, this operation is `POST /v3/on_page/instant_pages.ai` (base URL `https://api.dataforseo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-instant-page-analysis.md) for the provider-specific parameters and requirements.

