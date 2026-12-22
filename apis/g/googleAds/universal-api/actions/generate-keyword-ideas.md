# Google Ads: Generate Keyword Ideas

Generates keyword ideas in Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-ideas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-ideas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "keywordSeed.keywords[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-keyword-ideas/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "keywordSeed.keywords[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID to generate keyword ideas for (without dashes). Example: `1234567890`. |
| `keywordSeed.keywords[]` | array<string> | yes | Keywords used as the idea-generation seed. |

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
      "keywordIdeaMetrics": {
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
| `keywordIdeaMetrics.avgMonthlySearches` | string |  |
| `keywordIdeaMetrics.competition` | string |  |
| `keywordIdeaMetrics.competitionIndex` | string |  |
| `keywordIdeaMetrics.highTopOfPageBidMicros` | string |  |
| `keywordIdeaMetrics.lowTopOfPageBidMicros` | string |  |
| `keywordIdeaMetrics.monthlySearchVolumes[].month` | string |  |
| `keywordIdeaMetrics.monthlySearchVolumes[].monthlySearches` | string |  |
| `keywordIdeaMetrics.monthlySearchVolumes[].year` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId:generateKeywordIdeas` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-keyword-ideas.md) for the provider-specific parameters and requirements.

