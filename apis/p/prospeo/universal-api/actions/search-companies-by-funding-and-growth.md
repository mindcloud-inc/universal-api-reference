# Prospeo: Search Companies by Funding and Growth

Finds companies in Prospeo by funding and growth.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-funding-and-growth/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-funding-and-growth/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": {
      "company_funding": {
        "stage": [
          "Series A",
          "Series B",
          "Series C"
        ],
        "funding_date": 365
      },
      "company_headcount_growth": {
        "max": 100,
        "min": 10,
        "timeframe_month": 12
      }
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies-by-funding-and-growth/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": {"company_funding":{"stage":["Series A","Series B","Series C"],"funding_date":365},"company_headcount_growth":{"max":100,"min":10,"timeframe_month":12}}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Company funding and growth filters. Default: `{"company_funding":{"stage":["Series A","Series B","Series C"],"funding_date":365},"company_headcount_growth":{"max":100,"min":10,"timeframe_month":12}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /search-company` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies-by-funding-and-growth.md) for the provider-specific parameters and requirements.

