# Calendarific: List Countries

Retrieves supported countries from Calendarific.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calendarific `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run', {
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
      "countryName": "Ava Chen",
      "flagUnicode": "string",
      "iso3166": "string",
      "supportedLanguages": 1,
      "totalHolidays": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryName` | string | Country name. |
| `flagUnicode` | string | Unicode flag for the country. |
| `iso3166` | string | ISO 3166 country code. |
| `supportedLanguages` | number | Number of supported languages for the country. |
| `totalHolidays` | number | Number of holidays supported for the country. |
| `uuid` | string | Calendarific country identifier. |

## Native endpoint

Through the native Calendarific API, this operation is `GET /countries` (base URL `https://calendarific.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-countries.md) for the provider-specific parameters and requirements.

