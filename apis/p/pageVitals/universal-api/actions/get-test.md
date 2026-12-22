# PageVitals: Get Test



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-test/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "testId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-test/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "testId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes |  |
| `testId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibilityScore": 1,
      "bestPracticesScore": 1,
      "budgetsAtRisk": [
        "string"
      ],
      "budgetsExceeded": [
        "string"
      ],
      "bytesTotal": 1,
      "chromeVersion": "string",
      "cls": 1,
      "cpuTotal": 1,
      "created": "string",
      "device": "string",
      "domElements": 1,
      "domMaxDepth": 1,
      "elapsedSec": 1,
      "fcp": 1,
      "lcp": 1,
      "lighthouseVersion": "string",
      "location": "string",
      "opportunities": [
        "string"
      ],
      "pageAlias": "string",
      "pageId": "string",
      "performanceScore": 1,
      "runner": "string",
      "seoScore": 1,
      "seriesId": "string",
      "speedIndex": 1,
      "status": "string",
      "tbt": 1,
      "testId": "string",
      "tti": 1,
      "url": "https://example.com",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessibilityScore` | number |  |
| `bestPracticesScore` | number |  |
| `budgetsAtRisk` | array<string> |  |
| `budgetsExceeded` | array<string> |  |
| `bytesTotal` | number |  |
| `chromeVersion` | string |  |
| `cls` | number |  |
| `cpuTotal` | number |  |
| `created` | string |  |
| `device` | string |  |
| `domElements` | number |  |
| `domMaxDepth` | number |  |
| `elapsedSec` | number |  |
| `fcp` | number |  |
| `lcp` | number |  |
| `lighthouseVersion` | string |  |
| `location` | string |  |
| `opportunities` | array<string> |  |
| `pageAlias` | string |  |
| `pageId` | string |  |
| `performanceScore` | number |  |
| `runner` | string |  |
| `seoScore` | number |  |
| `seriesId` | string |  |
| `speedIndex` | number |  |
| `status` | string |  |
| `tbt` | number |  |
| `testId` | string |  |
| `tti` | number |  |
| `url` | string |  |
| `website` | string |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/tests/:testId` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-test.md) for the provider-specific parameters and requirements.

