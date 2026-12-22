# PageVitals: List Tests in Test Series



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-tests-in-test-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-tests-in-test-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "seriesId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-tests-in-test-series/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "seriesId": "string"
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
| `seriesId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibilityScore": 1,
      "bestPracticesScore": 1,
      "budgetsAtRisk": 1,
      "budgetsExceeded": 1,
      "created": "string",
      "device": "string",
      "id": "string",
      "opportunityCount": 1,
      "page": {},
      "performanceScore": 1,
      "seoScore": 1,
      "status": "string",
      "url": "https://example.com"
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
| `budgetsAtRisk` | number |  |
| `budgetsExceeded` | number |  |
| `created` | string |  |
| `device` | string |  |
| `id` | string |  |
| `opportunityCount` | number |  |
| `page` | object |  |
| `performanceScore` | number |  |
| `seoScore` | number |  |
| `status` | string |  |
| `url` | string |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/testseries/:seriesId` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tests-in-test-series.md) for the provider-specific parameters and requirements.

