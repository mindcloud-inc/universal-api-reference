# Companies House: Get Company Officer Appointment

Retrieves a company officer appointment from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-officer-appointment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-officer-appointment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appointmentId": "string",
    "companyNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-officer-appointment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appointmentId": "string",
      "companyNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appointmentId` | string | yes | The appointment ID. |
| `companyNumber` | string | yes | The company number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "appointed_on": "string",
      "etag": "string",
      "is_pre_1992_appointment": true,
      "links": {},
      "name": "Ava Chen",
      "officer_role": "string",
      "person_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `appointed_on` | string |  |
| `etag` | string |  |
| `is_pre_1992_appointment` | boolean |  |
| `links` | object |  |
| `name` | string |  |
| `officer_role` | string |  |
| `person_number` | string |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/appointments/:appointment_id` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-officer-appointment.md) for the provider-specific parameters and requirements.

