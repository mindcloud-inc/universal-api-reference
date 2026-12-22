# COVID-19 JHU CSSE: List Global Confirmed Time Series

Retrieves global confirmed COVID-19 time series rows.

```
POST https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-global-confirmed-time-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a COVID-19 JHU CSSE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-global-confirmed-time-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-global-confirmed-time-series/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "countryRegion": "string",
      "dateValues": [
        {}
      ],
      "lat": 1,
      "long": 1,
      "provinceState": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryRegion` | string | Country or region name. |
| `dateValues` | array<object> | Cumulative confirmed-case values by ISO date. |
| `lat` | number | Latitude for the reported location. |
| `long` | number | Longitude for the reported location. |
| `provinceState` | string | Province or state name when provided by the source row. |

## Native endpoint

Through the native COVID-19 JHU CSSE API, this operation is `GET /csse_covid_19_time_series/time_series_covid19_confirmed_global.csv` (base URL `https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-global-confirmed-time-series.md) for the provider-specific parameters and requirements.

