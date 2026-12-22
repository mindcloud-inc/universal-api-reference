# Worldwide Bank Holidays: List Public Holidays



```
POST https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-public-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worldwide Bank Holidays `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-public-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2026",
    "countryCode": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/list-public-holidays/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": "2026",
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
| `year` | number | yes | Calendar year for holiday lookup. Default: `2026`. |
| `countryCode` | string | yes | ISO 3166-1 alpha-2 country code, such as US or DE. Default: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "counties": [
        "string"
      ],
      "countryCode": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "fixed": true,
      "global": true,
      "launchYear": 1,
      "localName": "Ava Chen",
      "name": "Ava Chen",
      "types": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `counties` | array<string> | ISO 3166-2 subdivision codes where applicable. |
| `countryCode` | string | ISO 3166-1 alpha-2 country code. |
| `date` | date | Holiday date. |
| `fixed` | boolean | Whether the holiday occurs on the same date each year. |
| `global` | boolean | Whether the holiday applies to the entire country. |
| `launchYear` | number | Year the holiday was first observed. |
| `localName` | string | Local name of the holiday. |
| `name` | string | English holiday name. |
| `types` | array<string> | Holiday type values such as Public, Bank, School, Authorities, Optional, or Observance. |

## Native endpoint

Through the native Worldwide Bank Holidays API, this operation is `GET /api/v3/PublicHolidays/{{year}}/{{countryCode}}` (base URL `https://date.nager.at`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-holidays.md) for the provider-specific parameters and requirements.

