# Less Annoying CRM: Update Event



```
POST https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/update-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Less Annoying CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/update-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/update-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | The event Id to update. |
| `name` | string | no | Updated event name. |
| `startDate` | date | no | Updated start date and time. |
| `endDate` | date | no | Updated end date and time. |
| `isAllDay` | boolean | no | Whether this is an all-day event. |
| `location` | string | no | Updated event location. |
| `description` | string | no | Updated event description. |
| `calendarId` | string | no | Updated calendar Id. |
| `recurrenceRule` | string | no | Updated RFC5545 recurrence rule. |
| `endRecurrenceRule` | date | no | Updated recurrence end date. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Less Annoying CRM API returns.

## Native endpoint

Through the native Less Annoying CRM API, this operation is `POST /` (base URL `https://api.lessannoyingcrm.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-event.md) for the provider-specific parameters and requirements.

