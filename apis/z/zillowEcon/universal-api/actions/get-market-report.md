# Zillow Econ: Get market report

Retrieves market report data from Zillow Econ.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow Econ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stateCodeFIPS": "48"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stateCodeFIPS": "48"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stateCodeFIPS` | string | yes | Two-digit state FIPS code for the market report region. Default: `48`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createDate": "2026-05-07T12:00:00.000Z",
      "cutTypeKey": "string",
      "dataValue": 1,
      "id": 1,
      "metricTypeKey": "string",
      "municipalCodeFIPS": "string",
      "region": "string",
      "regionCity": "string",
      "regionCounty": "string",
      "regionID": 1,
      "regionMetro": "string",
      "regionState": "string",
      "regionType": "string",
      "regionTypeID": 1,
      "releaseDate": "2026-05-07T12:00:00.000Z",
      "stateCodeFIPS": "string",
      "timePeriodEndDateTime": "2026-05-07T12:00:00.000Z",
      "timePeriodTypeKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createDate` | date | Date the metric was created. |
| `cutTypeKey` | string | Unique key indicating the cut combination for this record. |
| `dataValue` | number | Metric value. |
| `id` | number | Unique identifier of the imported record. |
| `metricTypeKey` | string | Unique key for the metric type. |
| `municipalCodeFIPS` | string | Three-digit FIPS municipal code. |
| `region` | string | Region name. |
| `regionCity` | string | City containing the region. |
| `regionCounty` | string | County containing the region. |
| `regionID` | number | Unique region identifier. |
| `regionMetro` | string | Metro containing the region. |
| `regionState` | string | State containing the region. |
| `regionType` | string | Region type. |
| `regionTypeID` | number | Unique identifier of the region type. |
| `releaseDate` | date | Date the metric was released. |
| `stateCodeFIPS` | string | Two-digit FIPS state code. |
| `timePeriodEndDateTime` | date | End timestamp of the metric reporting window. |
| `timePeriodTypeKey` | string | Time window over which the metric is calculated. |

## Native endpoint

Through the native Zillow Econ API, this operation is `GET /zgecon/marketreport` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-market-report.md) for the provider-specific parameters and requirements.

