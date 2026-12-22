# Cliniko: Get Appointment Type

Retrieves an appointment type from your Cliniko account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cliniko/actions/get-appointment-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cliniko `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliniko/actions/get-appointment-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cliniko/actions/get-appointment-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Cliniko appointment type ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addDepositToAccountCredit": {},
      "appointmentConfirmationTemplateIds": {},
      "appointmentFollowUpTemplateIds": {},
      "appointmentReminderTemplateIds": {},
      "appointmentTypeBillableItems": {
        "links": {
          "self": "https://example.com"
        }
      },
      "appointmentTypeProducts": {
        "links": {
          "self": "https://example.com"
        }
      },
      "archivedAt": {},
      "billableItem": {
        "links": {
          "self": "https://example.com"
        }
      },
      "category": {},
      "color": "string",
      "createdAt": "string",
      "depositPrice": {},
      "description": {},
      "durationInMinutes": 1,
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "maxAttendees": 1,
      "name": "Ava Chen",
      "onlineBookingsLeadTimeHours": {},
      "onlinePaymentsEnabled": true,
      "onlinePaymentsMode": {},
      "practitioners": {
        "links": {
          "self": "https://example.com"
        }
      },
      "showInOnlineBookings": true,
      "telehealthEnabled": true,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addDepositToAccountCredit` | object |  |
| `appointmentConfirmationTemplateIds` | object |  |
| `appointmentFollowUpTemplateIds` | object |  |
| `appointmentReminderTemplateIds` | object |  |
| `appointmentTypeBillableItems.links.self` | string |  |
| `appointmentTypeProducts.links.self` | string |  |
| `archivedAt` | object |  |
| `billableItem.links.self` | string |  |
| `category` | object |  |
| `color` | string |  |
| `createdAt` | string |  |
| `depositPrice` | object |  |
| `description` | object |  |
| `durationInMinutes` | number |  |
| `id` | string |  |
| `links.self` | string |  |
| `maxAttendees` | number |  |
| `name` | string |  |
| `onlineBookingsLeadTimeHours` | object |  |
| `onlinePaymentsEnabled` | boolean |  |
| `onlinePaymentsMode` | object |  |
| `practitioners.links.self` | string |  |
| `showInOnlineBookings` | boolean |  |
| `telehealthEnabled` | boolean |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Cliniko API, this operation is `GET /appointment_types/:id` (base URL `https://api.au5.cliniko.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-appointment-type.md) for the provider-specific parameters and requirements.

