# Influenza and Covid-19: List Provisional Respiratory Death Percentages



```
POST https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-provisional-respiratory-death-percentages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Influenza and Covid-19 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-provisional-respiratory-death-percentages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-provisional-respiratory-death-percentages/run', {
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
| `pathogen` | string | no | Filter to a CDC pathogen value, such as COVID-19, Influenza, or RSV. |
| `weekEnd` | date | no | Filter to an exact CDC week ending timestamp, for example 2024-10-05T00:00:00.000. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `where` | string | no | Optional advanced SoQL where clause for CDC Data.CDC.gov filtering. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pathogen": "string",
      "percent_deaths": 1,
      "week_end": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pathogen` | string | Respiratory pathogen. |
| `percent_deaths` | number | Provisional percentage of total deaths. |
| `week_end` | date | CDC week ending date. |

## Native endpoint

Through the native Influenza and Covid-19 API, this operation is `GET /resource/4bc2-bbpq.json` (base URL `https://data.cdc.gov`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-provisional-respiratory-death-percentages.md) for the provider-specific parameters and requirements.

