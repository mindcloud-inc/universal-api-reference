# EODHD: Get General Fundamentals

Retrieves general fundamentals for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-general-fundamentals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-general-fundamentals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL.US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-general-fundamentals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL.US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | EODHD ticker in `{symbol}.{exchange}` format, such as `AAPL.US`. Example: `AAPL.US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Code": "string",
      "CountryISO": "string",
      "CountryName": "Ava Chen",
      "CurrencyCode": "string",
      "CurrencyName": "Ava Chen",
      "CurrencySymbol": "string",
      "Description": "string",
      "Exchange": "string",
      "FullTimeEmployees": 1,
      "Industry": "string",
      "ISIN": "string",
      "LogoURL": "https://example.com",
      "Name": "Ava Chen",
      "PrimaryTicker": "string",
      "Sector": "string",
      "Type": "string",
      "UpdatedAt": "2026-05-07T12:00:00.000Z",
      "WebURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | string | EODHD symbol code. |
| `CountryISO` | string | Country ISO code. |
| `CountryName` | string | Country name. |
| `CurrencyCode` | string | Currency code. |
| `CurrencyName` | string | Currency name. |
| `CurrencySymbol` | string | Currency symbol. |
| `Description` | string | Company description. |
| `Exchange` | string | Exchange code. |
| `FullTimeEmployees` | number | Full-time employee count. |
| `Industry` | string | Industry. |
| `ISIN` | string | ISIN. |
| `LogoURL` | string | Logo URL. |
| `Name` | string | Security or company name. |
| `PrimaryTicker` | string | Primary ticker. |
| `Sector` | string | Sector. |
| `Type` | string | Security type. |
| `UpdatedAt` | date | Last update date. |
| `WebURL` | string | Website URL. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-general-fundamentals.md) for the provider-specific parameters and requirements.

