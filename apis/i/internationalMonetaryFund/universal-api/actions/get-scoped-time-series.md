# International Monetary Fund: Get Scoped Time Series

Retrieves IMF time series by country, region, or group.

```
POST https://connect.mindcloud.co/v2/universal/apps/internationalMonetaryFund/actions/get-scoped-time-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a International Monetary Fund `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/internationalMonetaryFund/actions/get-scoped-time-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indicatorId": "NGDP_RPCH",
    "selectionPath": "USA/CHN"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/internationalMonetaryFund/actions/get-scoped-time-series/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indicatorId": "NGDP_RPCH",
      "selectionPath": "USA/CHN"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indicatorId` | string | yes | IMF indicator identifier, such as NGDP_RPCH for real GDP growth. Example: `NGDP_RPCH`. |
| `selectionPath` | string | yes | Slash-delimited country, region, or analytical-group IDs, such as USA/CHN or EUQ. Example: `USA/CHN`. |
| `periods` | string | no | Optional comma-separated list of years to restrict the series, for example 2019,2020. Example: `2019,2020`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "values": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Indicator identifier. |
| `values` | object | Mapping of selected entity identifiers to period-value maps. |

## Native endpoint

Through the native International Monetary Fund API, this operation is `GET /:indicatorId/:selectionPath` (base URL `https://www.imf.org/external/datamapper/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scoped-time-series.md) for the provider-specific parameters and requirements.

