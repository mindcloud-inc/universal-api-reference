# Google Ads: Generate Keyword Historical Metrics

Generates keyword historical metrics in Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-historical-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-historical-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "keywords[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-historical-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "keywords[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID to generate historical metrics for (without dashes). Example: `1234567890`. |
| `keywords[]` | array<string> | yes | Keywords for historical metrics lookup. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | no | Resource name of the language constant. Example: `languageConstants/1000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "keywordMetrics": {
        "avgMonthlySearches": "string",
        "competition": "string",
        "competitionIndex": "string",
        "highTopOfPageBidMicros": "string",
        "lowTopOfPageBidMicros": "string",
        "monthlySearchVolumes": [
          {
            "month": "string",
            "monthlySearches": "string",
            "year": "string"
          }
        ]
      },
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `keywordMetrics.avgMonthlySearches` | string |  |
| `keywordMetrics.competition` | string |  |
| `keywordMetrics.competitionIndex` | string |  |
| `keywordMetrics.highTopOfPageBidMicros` | string |  |
| `keywordMetrics.lowTopOfPageBidMicros` | string |  |
| `keywordMetrics.monthlySearchVolumes[].month` | string |  |
| `keywordMetrics.monthlySearchVolumes[].monthlySearches` | string |  |
| `keywordMetrics.monthlySearchVolumes[].year` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId:generateKeywordHistoricalMetrics` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-keyword-historical-metrics.md) for the provider-specific parameters and requirements.

