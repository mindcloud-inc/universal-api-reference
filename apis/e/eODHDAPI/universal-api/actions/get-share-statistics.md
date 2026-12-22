# EODHD: Get Share Statistics

Retrieves share statistics for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-share-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-share-statistics/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-share-statistics/run', {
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
      "PercentInsiders": 1,
      "PercentInstitutions": 1,
      "SharesFloat": 1,
      "SharesOutstanding": 1,
      "SharesShort": 1,
      "SharesShortPriorMonth": 1,
      "ShortPercentFloat": 1,
      "ShortPercentOutstanding": 1,
      "ShortRatio": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `PercentInsiders` | number | Insider ownership percentage. |
| `PercentInstitutions` | number | Institutional ownership percentage. |
| `SharesFloat` | number | Shares float. |
| `SharesOutstanding` | number | Shares outstanding. |
| `SharesShort` | number | Shares short. |
| `SharesShortPriorMonth` | number | Prior-month shares short. |
| `ShortPercentFloat` | number | Short percentage of float. |
| `ShortPercentOutstanding` | number | Short percentage of outstanding shares. |
| `ShortRatio` | number | Short ratio. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-share-statistics.md) for the provider-specific parameters and requirements.

