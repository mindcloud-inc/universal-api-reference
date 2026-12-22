# GSA Per Diem: List Per Diem Rates by State

Retrieves per diem rates from GSA Per Diem by state.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-per-diem-rates-by-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Per Diem `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-per-diem-rates-by-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "state": "VA",
    "year": "2026"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-per-diem-rates-by-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "state": "VA",
      "year": "2026"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | string | yes | Two-letter destination state abbreviation. Example: `VA`. |
| `year` | string | yes | Fiscal year of travel. GSA documents up to three years available. Example: `2026`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": {},
      "rates": [
        {}
      ],
      "request": {},
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | object | Error details returned by the API; observed as null in successful responses. |
| `rates` | array<object> | Per diem rate results for the requested state and fiscal year. |
| `request` | object | Request metadata returned by the API; observed as null in successful responses. |
| `version` | string | API version field; observed as null in successful responses. |

## Native endpoint

Through the native GSA Per Diem API, this operation is `GET /rates/state/:state/year/:year` (base URL `https://api.gsa.gov/travel/perdiem/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-per-diem-rates-by-state.md) for the provider-specific parameters and requirements.

