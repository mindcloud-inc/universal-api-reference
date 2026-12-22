# Calculate Working Day: Basic Next Working Day

Retrieves the next Monday-to-Friday working day.

```
POST https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculate Working Day `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-29"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-04-29"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "input_date": "string",
      "message_from_developer": "string",
      "more_info": "string",
      "next_working_day": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `input_date` | string | Input date returned by the API. |
| `message_from_developer` | string | Provider message. |
| `more_info` | string | Provider information URL. |
| `next_working_day` | string | Next working day after the input date. |

## Native endpoint

Through the native Calculate Working Day API, this operation is `GET /basicNextWorkingDay/` (base URL `https://api.mightora.io/calculate-working-day`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/basic-next-working-day.md) for the provider-specific parameters and requirements.

