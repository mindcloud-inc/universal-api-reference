# Finnhub: Get Company Profile

Retrieves a company profile from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-company-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-company-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-company-profile/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | no | Company symbol, such as AAPL. Example: `e.g. AAPL`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isin` | string | no | Optional ISIN identifier for the company. Example: `e.g. US0378331005`. |
| `cusip` | string | no | Optional CUSIP identifier for the company. Example: `e.g. 037833100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "currency": "string",
      "estimateCurrency": "string",
      "exchange": "string",
      "finnhubIndustry": "string",
      "ipo": "2026-05-07T12:00:00.000Z",
      "logo": "string",
      "marketCapitalization": 1,
      "name": "Ava Chen",
      "phone": "string",
      "shareOutstanding": 1,
      "ticker": "string",
      "weburl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `currency` | string |  |
| `estimateCurrency` | string |  |
| `exchange` | string |  |
| `finnhubIndustry` | string |  |
| `ipo` | date |  |
| `logo` | string |  |
| `marketCapitalization` | number |  |
| `name` | string |  |
| `phone` | string |  |
| `shareOutstanding` | number |  |
| `ticker` | string |  |
| `weburl` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/profile2` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-profile.md) for the provider-specific parameters and requirements.

