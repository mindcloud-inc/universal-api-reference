# LinkedIn Ads Reports: Get Campaign Analytics

Retrieves campaign analytics from LinkedIn Ads Reports.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn Ads Reports `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "facet": "campaigns=List(urn%3Ali%3AsponsoredCampaign%3A123456)",
    "startYear": "2026",
    "startMonth": "4",
    "startDay": "1",
    "endYear": "2026",
    "endMonth": "4",
    "endDay": "26",
    "timeGranularity": "DAILY"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-campaign-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "facet": "campaigns=List(urn%3Ali%3AsponsoredCampaign%3A123456)",
      "startYear": "2026",
      "startMonth": "4",
      "startDay": "1",
      "endYear": "2026",
      "endMonth": "4",
      "endDay": "26",
      "timeGranularity": "DAILY"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `facet` | string | yes | LinkedIn campaign facet expression, for example campaigns=List(urn%3Ali%3AsponsoredCampaign%3A123456). Default: `campaigns=List(urn%3Ali%3AsponsoredCampaign%3A123456)`. |
| `startYear` | number | yes | Start date year. Default: `2026`. |
| `startMonth` | number | yes | Start date month. Default: `4`. |
| `startDay` | number | yes | Start date day. Default: `1`. |
| `endYear` | number | yes | End date year. Default: `2026`. |
| `endMonth` | number | yes | End date month. Default: `4`. |
| `endDay` | number | yes | End date day. Default: `26`. |
| `timeGranularity` | string | yes | Time grouping for the report, such as DAILY or ALL. Default: `DAILY`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "costInLocalCurrency": 1,
      "dateRange": {},
      "externalWebsiteConversions": 1,
      "impressions": 1,
      "landingPageClicks": 1,
      "pivotValues": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number |  |
| `costInLocalCurrency` | number |  |
| `dateRange` | object |  |
| `externalWebsiteConversions` | number |  |
| `impressions` | number |  |
| `landingPageClicks` | number |  |
| `pivotValues` | array<string> |  |

## Native endpoint

Through the native LinkedIn Ads Reports API, this operation is `GET /rest/adAnalytics?q=analytics&pivot=CAMPAIGN&dateRange=(start:(year:{{startYear}},month:{{startMonth}},day:{{startDay}}),end:(year:{{endYear}},month:{{endMonth}},day:{{endDay}}))&timeGranularity={{timeGranularity}}&{{facet}}` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-analytics.md) for the provider-specific parameters and requirements.

