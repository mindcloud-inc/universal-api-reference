# Google Ads: Get Conversion Action Performance Report

Retrieves a conversion action performance report from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-conversion-action-performance-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-conversion-action-performance-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/get-conversion-action-performance-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890"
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
| `startDate` | string | no | Optional start date (YYYY-MM-DD). Example: `2026-02-01`. |
| `endDate` | string | no | Optional end date (YYYY-MM-DD). Example: `2026-02-28`. |
| `filterClause` | string | no | Optional GAQL filter clause fragment without WHERE (advanced). Example: `metrics.conversions > 0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {
        "resourceName": "Ava Chen"
      },
      "metrics": {
        "allConversions": 1,
        "conversions": 1,
        "conversionsValue": 1
      },
      "segments": {
        "conversionAction": "string",
        "conversionActionName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign.resourceName` | string |  |
| `metrics.allConversions` | number |  |
| `metrics.conversions` | number |  |
| `metrics.conversionsValue` | number |  |
| `segments.conversionAction` | string |  |
| `segments.conversionActionName` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversion-action-performance-report.md) for the provider-specific parameters and requirements.

