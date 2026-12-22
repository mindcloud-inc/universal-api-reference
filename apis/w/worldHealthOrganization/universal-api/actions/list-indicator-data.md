# World Health Organization: List Indicator Data

Retrieves data for an indicator from the World Health Organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicator-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World Health Organization `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicator-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indicatorCode": "WHOSIS_000001"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicator-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indicatorCode": "WHOSIS_000001"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indicatorCode` | string | yes | WHO indicator code to read observations for, such as WHOSIS_000001. Example: `WHOSIS_000001`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `odataFilter` | string | no | Optional OData $filter expression, for example SpatialDim eq 'BRA' or TimeDim eq 2020. Example: `SpatialDim eq 'BRA'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Date": "2026-05-07T12:00:00.000Z",
      "Dim1": "string",
      "Dim1Type": "string",
      "High": 1,
      "Id": 1,
      "IndicatorCode": "string",
      "Low": 1,
      "NumericValue": 1,
      "ParentLocation": "string",
      "ParentLocationCode": "string",
      "SpatialDim": "string",
      "SpatialDimType": "string",
      "TimeDim": 1,
      "TimeDimensionValue": "string",
      "TimeDimType": "string",
      "Value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Date` | date |  |
| `Dim1` | string |  |
| `Dim1Type` | string |  |
| `High` | number |  |
| `Id` | number |  |
| `IndicatorCode` | string |  |
| `Low` | number |  |
| `NumericValue` | number |  |
| `ParentLocation` | string |  |
| `ParentLocationCode` | string |  |
| `SpatialDim` | string |  |
| `SpatialDimType` | string |  |
| `TimeDim` | number |  |
| `TimeDimensionValue` | string |  |
| `TimeDimType` | string |  |
| `Value` | string |  |

## Native endpoint

Through the native World Health Organization API, this operation is `GET /:indicatorCode` (base URL `https://ghoapi.azureedge.net/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-indicator-data.md) for the provider-specific parameters and requirements.

