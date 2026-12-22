# Energy Information Administration: Query Electricity State Electricity Profiles Emissions By State By Fuel Data

Retrieves state electricity profile emissions by fuel data from EIA.

```
POST https://connect.mindcloud.co/v2/universal/apps/energyInformationAdministration/actions/query-electricity-state-electricity-profiles-emissions-by-state-by-fuel-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Energy Information Administration `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/energyInformationAdministration/actions/query-electricity-state-electricity-profiles-emissions-by-state-by-fuel-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/energyInformationAdministration/actions/query-electricity-state-electricity-profiles-emissions-by-state-by-fuel-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `dataColumns` | string | no | One or more EIA data column IDs to return. Accepts multiple values as an array. |
| `frequency` | string | no | Optional EIA frequency code for the dataset, such as annual, monthly, daily, or hourly where supported. |
| `start` | string | no | Optional inclusive start period in the format supported by the selected EIA route. Example: `2024`. |
| `end` | string | no | Optional inclusive end period in the format supported by the selected EIA route. Example: `2025`. |
| `facetFiltersJson` | string | no | Optional JSON object mapping EIA facet IDs to one or more values. Example: {"stateid":["CA"]}. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Energy Information Administration API returns.

## Native endpoint

Through the native Energy Information Administration API, this operation is `GET /electricity/state-electricity-profiles/emissions-by-state-by-fuel/data` (base URL `https://api.eia.gov/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-electricity-state-electricity-profiles-emissions-by-state-by-fuel-data.md) for the provider-specific parameters and requirements.

