# EODHD: Get Exchange Details

Retrieves trading hours and holidays for an exchange from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-exchange-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-exchange-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchangeCode": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-exchange-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchangeCode": "US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchangeCode` | string | yes | EODHD exchange code for exchange details. Example: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ActiveTickers": 1,
      "Code": "string",
      "Country": "string",
      "Currency": "string",
      "Name": "Ava Chen",
      "OperatingMIC": "string",
      "PreviousDayUpdatedTickers": 1,
      "Timezone": "string",
      "UpdatedTickers": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ActiveTickers` | number | Active ticker count. |
| `Code` | string | Exchange code. |
| `Country` | string | Country name. |
| `Currency` | string | Exchange currency. |
| `Name` | string | Exchange name. |
| `OperatingMIC` | string | Operating MIC. |
| `PreviousDayUpdatedTickers` | number | Previous-day updated ticker count. |
| `Timezone` | string | Exchange timezone. |
| `UpdatedTickers` | number | Updated ticker count. |

## Native endpoint

Through the native EODHD API, this operation is `GET /exchange-details/{exchangeCode}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-exchange-details.md) for the provider-specific parameters and requirements.

