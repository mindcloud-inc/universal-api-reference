# IntakeQ: Get Appointment

Retrieves an appointment from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-appointment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-appointment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appointmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-appointment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appointmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appointmentId` | string | yes | The IntakeQ appointment ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalClients": [
        {}
      ],
      "cancellationDate": "string",
      "clientDateOfBirth": "string",
      "clientEmail": "ava@example.com",
      "clientId": 1,
      "clientName": "Ava Chen",
      "clientPhone": "string",
      "customFields": [
        {}
      ],
      "dateCreated": 1,
      "duration": 1,
      "endDate": 1,
      "id": "string",
      "intakeId": "string",
      "invoiceId": "string",
      "invoiceNumber": 1,
      "lastModified": 1,
      "locationId": "string",
      "locationName": "Ava Chen",
      "practitionerEmail": "ava@example.com",
      "practitionerName": "Ava Chen",
      "price": 1,
      "serviceId": "string",
      "serviceName": "Ava Chen",
      "startDate": 1,
      "status": "string",
      "telehealthInfo": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalClients` | array<object> |  |
| `cancellationDate` | string |  |
| `clientDateOfBirth` | string |  |
| `clientEmail` | string |  |
| `clientId` | number |  |
| `clientName` | string |  |
| `clientPhone` | string |  |
| `customFields` | array<object> |  |
| `dateCreated` | number |  |
| `duration` | number |  |
| `endDate` | number |  |
| `id` | string |  |
| `intakeId` | string |  |
| `invoiceId` | string |  |
| `invoiceNumber` | number |  |
| `lastModified` | number |  |
| `locationId` | string |  |
| `locationName` | string |  |
| `practitionerEmail` | string |  |
| `practitionerName` | string |  |
| `price` | number |  |
| `serviceId` | string |  |
| `serviceName` | string |  |
| `startDate` | number |  |
| `status` | string |  |
| `telehealthInfo` | object |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /appointments/{appointmentId}` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-appointment.md) for the provider-specific parameters and requirements.

