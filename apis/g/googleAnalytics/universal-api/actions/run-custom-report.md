# Google Analytics: Run Custom Report



```
POST https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/run-custom-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/run-custom-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "123456789",
    "dateRanges[]": [
      {
        "endDate": "today",
        "startDate": "30daysAgo"
      }
    ],
    "dimensions[]": [
      {}
    ],
    "metrics[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/run-custom-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "123456789",
      "dateRanges[]": [{"endDate":"today","startDate":"30daysAgo"}],
      "dimensions[]": [{}],
      "metrics[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | string | yes | GA4 property ID without the properties/ prefix Example: `123456789`. |
| `dateRanges[]` | array<object> | yes | Default: `[{"endDate":"today","startDate":"30daysAgo"}]`. |
| `dimensions[]` | array<object> | yes | GA4 dimensions as objects with a name field |
| `metrics[]` | array<object> | yes | GA4 metrics as objects with a name field |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderBys[]` | array<object> | no |  |
| `limit` | number | no | Default: `1000`. |
| `offset` | number | no | Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dimensionHeaders": [
        {}
      ],
      "kind": "string",
      "metadata": {},
      "metricHeaders": [
        {}
      ],
      "rowCount": 1,
      "rows": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dimensionHeaders` | array<object> | Requested dimension columns in response order |
| `kind` | string | Google Analytics response type |
| `metadata` | object | Property currency and timezone metadata |
| `metricHeaders` | array<object> | Requested metric columns in response order |
| `rowCount` | number | Total number of rows matching the report |
| `rows` | array<object> | Report rows containing dimensionValues and metricValues |

## Native endpoint

Through the native Google Analytics API, this operation is `POST https://analyticsdata.googleapis.com/v1beta/properties/:propertyId:urlEnd` (base URL `https://analyticsdata.googleapis.com/v1beta`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-custom-report.md) for the provider-specific parameters and requirements.

