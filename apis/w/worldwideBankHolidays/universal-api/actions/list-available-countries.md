# Worldwide Bank Holidays: List Available Countries



```
POST https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-available-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worldwide Bank Holidays `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-available-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-available-countries/run', {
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
      "countryCode": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string | ISO 3166-1 alpha-2 country code. |
| `name` | string | Common country name. |

## Native endpoint

Through the native Worldwide Bank Holidays API, this operation is `GET /api/v3/AvailableCountries` (base URL `https://date.nager.at`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-countries.md) for the provider-specific parameters and requirements.

