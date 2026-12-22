# EODHD: List Supported Exchanges

Retrieves supported exchanges from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run', {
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
      "Code": "string",
      "Country": "string",
      "CountryISO2": "string",
      "CountryISO3": "string",
      "Currency": "string",
      "Name": "Ava Chen",
      "OperatingMIC": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | string | EODHD exchange code. |
| `Country` | string | Country name. |
| `CountryISO2` | string | ISO alpha-2 country code. |
| `CountryISO3` | string | ISO alpha-3 country code. |
| `Currency` | string | Exchange currency code. |
| `Name` | string | Exchange display name. |
| `OperatingMIC` | string | Operating MIC code or comma-separated MIC list. |

## Native endpoint

Through the native EODHD API, this operation is `GET /exchanges-list/` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-exchanges.md) for the provider-specific parameters and requirements.

