# Calculate Working Day: First And Last Working Day Of Month

Retrieves a month's first and last working days.

```
POST https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/first-and-last-working-day-of-month/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculate Working Day `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/first-and-last-working-day-of-month/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-29",
    "working_days": "1,2,3,4,5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/first-and-last-working-day-of-month/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-04-29",
      "working_days": "1,2,3,4,5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | date | yes | Input date in YYYY-MM-DD format. Example: `2026-04-29`. |
| `working_days` | string | yes | Comma-separated weekday numbers where Monday is 1. Default is 1,2,3,4,5. Default: `1,2,3,4,5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "first_working_day_of_month": "string",
      "input_date": "string",
      "last_working_day_of_month": "string",
      "message_from_developer": "string",
      "more_info": "string",
      "non_working_days": [
        "string"
      ],
      "working_days": [
        "string"
      ],
      "working_days_in_words": [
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
| `first_working_day_of_month` | string | First working day in the input date's month. |
| `input_date` | string | Input date returned by the API. |
| `last_working_day_of_month` | string | Last working day in the input date's month. |
| `message_from_developer` | string | Provider message. |
| `more_info` | string | Provider information URL. |
| `non_working_days` | array<string> | Non-working dates used in the calculation. |
| `working_days` | array<string> | Working day numbers used in the calculation. |
| `working_days_in_words` | array<string> | Working day names used in the calculation. |

## Native endpoint

Through the native Calculate Working Day API, this operation is `GET /firstAndLastWorkingDayOfMonth/` (base URL `https://api.mightora.io/calculate-working-day`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/first-and-last-working-day-of-month.md) for the provider-specific parameters and requirements.

