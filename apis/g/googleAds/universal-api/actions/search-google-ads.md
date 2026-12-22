# Google Ads: Search Google Ads

Searches Google Ads using a custom GAQL query.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/search-google-ads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/search-google-ads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT campaign.id, campaign.name, metrics.impressions, metrics.clicks, metrics.cost_micros FROM campaign",
    "startDate": "2026-02-01",
    "endDate": "2026-02-28"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/search-google-ads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT campaign.id, campaign.name, metrics.impressions, metrics.clicks, metrics.cost_micros FROM campaign",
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
| `query` | string | yes | GAQL query to execute. Use field names from the Google Ads Fields reference. Default: `SELECT campaign.id, campaign.name, metrics.impressions, metrics.clicks, metrics.cost_micros FROM campaign`. Example: `SELECT campaign.id, campaign.name, metrics.impressions, metrics.clicks, metrics.cost_micros FROM campaign`. |
| `startDate` | string | yes | Start date for the automatic segments.date filter (YYYY-MM-DD). Example: `2026-02-01`. |
| `endDate` | string | yes | End date for the automatic segments.date filter (YYYY-MM-DD). Example: `2026-02-28`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customer": {
        "descriptiveName": "Ava Chen",
        "id": "string",
        "resourceName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customer.descriptiveName` | string |  |
| `customer.id` | string |  |
| `customer.resourceName` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-ads.md) for the provider-specific parameters and requirements.

