# serviceminder.io: Find Appointment

Retrieves an appointment from ServiceMinder by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-appointment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-appointment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appointmentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/find-appointment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appointmentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appointmentId` | number | yes | Appointment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentId": 1,
      "contactId": 1,
      "invoiceId": 1,
      "message": "string",
      "notificationOptions": [
        "string"
      ],
      "resultCode": 1,
      "serviceId": 1,
      "serviceName": "Ava Chen",
      "slots": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentId` | number |  |
| `contactId` | number |  |
| `invoiceId` | number |  |
| `message` | string |  |
| `notificationOptions` | array<string> |  |
| `resultCode` | number |  |
| `serviceId` | number |  |
| `serviceName` | string |  |
| `slots` | array<object> |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /appointments/find` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-appointment.md) for the provider-specific parameters and requirements.

