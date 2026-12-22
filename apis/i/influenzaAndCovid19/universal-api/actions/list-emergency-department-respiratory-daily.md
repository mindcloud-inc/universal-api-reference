# Influenza and Covid-19: List Emergency Department Respiratory Daily



```
POST https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-emergency-department-respiratory-daily/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Influenza and Covid-19 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-emergency-department-respiratory-daily/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influenzaAndCovid19/actions/list-emergency-department-respiratory-daily/run', {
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
| `pathogen` | string | no | Filter to a CDC pathogen value such as COVID-19, Influenza, RSV, Combined, or ARI. |
| `geography` | string | no | Filter to a geography value in the CDC dataset, such as United States or a state name. |
| `date` | date | no | Filter to an exact CDC date timestamp, for example 2022-09-25T00:00:00.000. |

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
      "date": "2026-05-07T12:00:00.000Z",
      "geography": "string",
      "pathogen": "string",
      "percent_visits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | CDC observation date. |
| `geography` | string | Geographic area reported by CDC. |
| `pathogen` | string | Respiratory pathogen or illness category. |
| `percent_visits` | number | Percentage of emergency department visits. |

## Native endpoint

Through the native Influenza and Covid-19 API, this operation is `GET /resource/vjzj-u7u8.json` (base URL `https://data.cdc.gov`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-emergency-department-respiratory-daily.md) for the provider-specific parameters and requirements.

