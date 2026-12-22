# Google Ads: Get Keyword Performance



```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-keyword-performance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-keyword-performance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "startDate": "2026-02-01",
    "endDate": "2026-02-28"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-keyword-performance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "startDate": "2026-02-01",
      "endDate": "2026-02-28"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID to query (without dashes). Example: `1234567890`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date for the reporting window (YYYY-MM-DD). Example: `2026-02-01`. |
| `endDate` | string | yes | End date for the reporting window (YYYY-MM-DD). Example: `2026-02-28`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adGroup": {
        "id": "string",
        "name": "Ava Chen",
        "resourceName": "Ava Chen"
      },
      "adGroupCriterion": {
        "criterionId": "string",
        "keyword": {
          "matchType": "string",
          "text": "string"
        },
        "resourceName": "Ava Chen"
      },
      "campaign": {
        "id": "string",
        "name": "Ava Chen",
        "resourceName": "Ava Chen"
      },
      "keywordView": {
        "resourceName": "Ava Chen"
      },
      "metrics": {
        "clicks": "string",
        "conversions": 1,
        "costMicros": "string",
        "impressions": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adGroup.id` | string |  |
| `adGroup.name` | string |  |
| `adGroup.resourceName` | string |  |
| `adGroupCriterion.criterionId` | string |  |
| `adGroupCriterion.keyword.matchType` | string |  |
| `adGroupCriterion.keyword.text` | string |  |
| `adGroupCriterion.resourceName` | string |  |
| `campaign.id` | string |  |
| `campaign.name` | string |  |
| `campaign.resourceName` | string |  |
| `keywordView.resourceName` | string |  |
| `metrics.clicks` | string |  |
| `metrics.conversions` | number |  |
| `metrics.costMicros` | string |  |
| `metrics.impressions` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-keyword-performance.md) for the provider-specific parameters and requirements.

