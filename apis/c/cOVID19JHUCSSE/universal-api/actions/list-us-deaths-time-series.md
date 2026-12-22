# COVID-19 JHU CSSE: List US Deaths Time Series

Retrieves United States COVID-19 death time series rows.

```
POST https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-us-deaths-time-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a COVID-19 JHU CSSE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-us-deaths-time-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cOVID19JHUCSSE/actions/list-us-deaths-time-series/run', {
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
      "admin2": "string",
      "code3": 1,
      "combinedKey": "string",
      "countryRegion": "string",
      "dateValues": [
        {}
      ],
      "fips": 1,
      "iso2": "string",
      "iso3": "string",
      "lat": 1,
      "long": 1,
      "population": 1,
      "provinceState": "string",
      "uid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin2` | string | County or equivalent local administrative area. |
| `code3` | number | ISO numeric country code. |
| `combinedKey` | string | Combined source location label. |
| `countryRegion` | string | Country or region name. |
| `dateValues` | array<object> | Cumulative death values by ISO date. |
| `fips` | number | FIPS code when provided. |
| `iso2` | string | ISO alpha-2 country code. |
| `iso3` | string | ISO alpha-3 country code. |
| `lat` | number | Latitude for the reported location. |
| `long` | number | Longitude for the reported location. |
| `population` | number | Population for the location when provided. |
| `provinceState` | string | U.S. state or territory. |
| `uid` | number | JHU location UID. |

## Native endpoint

Through the native COVID-19 JHU CSSE API, this operation is `GET /csse_covid_19_time_series/time_series_covid19_deaths_US.csv` (base URL `https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-us-deaths-time-series.md) for the provider-specific parameters and requirements.

