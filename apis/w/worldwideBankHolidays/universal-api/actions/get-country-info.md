# Worldwide Bank Holidays: Get Country Info



```
POST https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/get-country-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worldwide Bank Holidays `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/get-country-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryCode": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/get-country-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryCode": "US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | yes | ISO 3166-1 alpha-2 country code, such as US or DE. Default: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "borders": [
        {}
      ],
      "commonName": "Ava Chen",
      "countryCode": "string",
      "officialName": "Ava Chen",
      "region": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `borders` | array<object> | Neighboring countries. |
| `commonName` | string | Common country name. |
| `countryCode` | string | ISO 3166-1 alpha-2 country code. |
| `officialName` | string | Official country name. |
| `region` | string | Geopolitical or continental region. |

## Native endpoint

Through the native Worldwide Bank Holidays API, this operation is `GET /api/v3/CountryInfo/{{countryCode}}` (base URL `https://date.nager.at`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-country-info.md) for the provider-specific parameters and requirements.

