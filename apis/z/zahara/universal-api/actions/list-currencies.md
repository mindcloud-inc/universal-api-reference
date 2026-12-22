# Zahara: List Currencies

Retrieves available currencies from the Zahara tenancy.

```
POST https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zahara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-currencies/run', {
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
      "CurrencyId": 1,
      "IsActive": true,
      "LastUpdated": "2026-05-07T12:00:00.000Z",
      "Name": "Ava Chen",
      "ShortName": "Ava Chen",
      "Symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CurrencyId` | number | Currency ID. |
| `IsActive` | boolean | Whether the currency is active. |
| `LastUpdated` | date | Last update timestamp. |
| `Name` | string | Currency name. |
| `ShortName` | string | Currency short code. |
| `Symbol` | string | Currency symbol. |

## Native endpoint

Through the native Zahara API, this operation is `GET /api/{{credentials.tenancyApiKey}}/Currencies` (base URL `https://api.myzahara.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-currencies.md) for the provider-specific parameters and requirements.

