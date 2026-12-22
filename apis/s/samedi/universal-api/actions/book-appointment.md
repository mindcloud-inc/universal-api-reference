# Samedi: Book Appointment

Books an appointment in Samedi.

```
POST https://connect.mindcloud.co/v2/universal/apps/samedi/actions/book-appointment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Samedi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samedi/actions/book-appointment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventCategoryId": "string",
    "eventTypeId": "string",
    "startsAt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/samedi/actions/book-appointment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventCategoryId": "string",
      "eventTypeId": "string",
      "startsAt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventCategoryId` | string | yes | Appointment category ID for the booking. |
| `eventTypeId` | string | yes | Appointment type ID for the booking. |
| `startsAt` | string | yes | Selected appointment start timestamp. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `doNotification` | boolean | no | Legacy consent flag that enables or disables both email and SMS notifications. |
| `allowEmailNotifications` | boolean | no | Consent flag for email notifications. |
| `allowSmsNotifications` | boolean | no | Consent flag for SMS notifications. |
| `ref` | string | no | Optional alphanumeric source identifier for the booking. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Samedi API returns.

## Native endpoint

Through the native Samedi API, this operation is `POST /booking/v3/book` (base URL `https://patient.samedi.de/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/book-appointment.md) for the provider-specific parameters and requirements.

