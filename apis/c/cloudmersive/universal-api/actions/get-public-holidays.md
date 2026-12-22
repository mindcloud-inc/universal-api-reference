# Cloudmersive: Get Public Holidays

Retrieves public holidays by country and year in Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-public-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-public-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-public-holidays/run', {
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
| `RawCountryInput` | string | no | Two-letter country code for the holiday lookup. |
| `Year` | string | no | Optional year for the holiday lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "publicHolidays": [
        {
          "englishName": "Ava Chen",
          "holidayType": "string",
          "localName": "Ava Chen",
          "nationwide": true,
          "occurrenceDate": "2026-05-07T12:00:00.000Z"
        }
      ],
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `publicHolidays` | array<object> |  |
| `publicHolidays[].englishName` | string |  |
| `publicHolidays[].holidayType` | string |  |
| `publicHolidays[].localName` | string |  |
| `publicHolidays[].nationwide` | boolean |  |
| `publicHolidays[].occurrenceDate` | date |  |
| `successful` | boolean |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/date-time/get/holidays` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-holidays.md) for the provider-specific parameters and requirements.

