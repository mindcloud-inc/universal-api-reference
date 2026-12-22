# LinkedIn Ads Reports: Get Ad Statistics

Retrieves ad statistics from LinkedIn Ads Reports.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-ad-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn Ads Reports `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-ad-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pivots": "List(ACCOUNT)",
    "facet": "accounts=List(urn%3Ali%3AsponsoredAccount%3A123456)",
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-ad-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pivots": "List(ACCOUNT)",
      "facet": "accounts=List(urn%3Ali%3AsponsoredAccount%3A123456)",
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
| `pivots` | string | yes | LinkedIn Rest.li pivot list, for example List(ACCOUNT). Default: `List(ACCOUNT)`. |
| `facet` | string | yes | LinkedIn reporting facet expression, for example accounts=List(urn%3Ali%3AsponsoredAccount%3A123456). Default: `accounts=List(urn%3Ali%3AsponsoredAccount%3A123456)`. |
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
      "comments": 1,
      "costInLocalCurrency": 1,
      "dateRange": {},
      "externalWebsiteConversions": 1,
      "follows": 1,
      "impressions": 1,
      "landingPageClicks": 1,
      "likes": 1,
      "pivotValues": [
        "string"
      ],
      "shares": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number |  |
| `comments` | number |  |
| `costInLocalCurrency` | number |  |
| `dateRange` | object |  |
| `externalWebsiteConversions` | number |  |
| `follows` | number |  |
| `impressions` | number |  |
| `landingPageClicks` | number |  |
| `likes` | number |  |
| `pivotValues` | array<string> |  |
| `shares` | number |  |

## Native endpoint

Through the native LinkedIn Ads Reports API, this operation is `GET /rest/adAnalytics?q=statistics&pivots={{pivots}}&dateRange=(start:(year:{{startYear}},month:{{startMonth}},day:{{startDay}}),end:(year:{{endYear}},month:{{endMonth}},day:{{endDay}}))&timeGranularity={{timeGranularity}}&{{facet}}` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ad-statistics.md) for the provider-specific parameters and requirements.

