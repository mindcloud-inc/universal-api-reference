# Fixer: Get Fluctuation Rates

Retrieves exchange rate fluctuations from Fixer.

```
POST https://connect.mindcloud.co/v2/universal/apps/fixer/actions/get-fluctuation-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fixer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fixer/actions/get-fluctuation-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fixer/actions/get-fluctuation-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date in YYYY-MM-DD format. Example: `YYYY-MM-DD`. |
| `endDate` | string | yes | End date in YYYY-MM-DD format. Example: `YYYY-MM-DD`. |
| `symbols` | string | no | Optional comma-separated list of currency codes to limit the returned rates. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `base` | string | no | Optional three-letter base currency code. Fixer defaults to EUR and some plans restrict custom base currencies. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "change": 1,
      "changePct": 1,
      "code": "string",
      "endRate": 1,
      "startRate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `change` | number | Absolute rate change across the period. |
| `changePct` | number | Percentage rate change across the period. |
| `code` | string | Three-letter ISO currency code. |
| `endRate` | number | Rate at the end date. |
| `startRate` | number | Rate at the start date. |

## Native endpoint

Through the native Fixer API, this operation is `GET /fluctuation` (base URL `https://data.fixer.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fluctuation-rates.md) for the provider-specific parameters and requirements.

