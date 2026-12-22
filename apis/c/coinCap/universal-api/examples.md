# CoinCap Universal API Examples

These examples use the MindCloud API key and CoinCap connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Assets

Retrieves assets from CoinCap.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "changePercent24Hr": "string",
      "explorer": "string",
      "id": "string",
      "marketCapUsd": "string",
      "maxSupply": "string",
      "name": "Ava Chen",
      "priceUsd": "string",
      "rank": "string",
      "supply": "string",
      "symbol": "string",
      "tokens": {},
      "volumeUsd24Hr": "string",
      "vwap24Hr": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Assets action reference](actions/list-assets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/coinCap/latest/actions/list-assets).
