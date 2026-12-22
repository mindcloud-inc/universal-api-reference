# Freshsales Classic: List All Appointments

Retrieves appointments from Freshsales Classic.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filter": "open"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-appointments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filter": "open"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | yes | Freshsales appointment filter. Use one documented filter at a time: open or complete. Default: `open`. Example: `open`. |
| `page` | number | no | Page number to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "createrId": 1,
      "description": "string",
      "endDate": "string",
      "fromDate": "string",
      "hasMultipleEmails": true,
      "id": 1,
      "isAllday": true,
      "location": "string",
      "outcomeId": 1,
      "provider": "string",
      "targetables": [
        {}
      ],
      "targetablesWithEmail": [
        {}
      ],
      "timeZone": "string",
      "title": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Appointment creation timestamp. |
| `createrId` | number | Creator user ID. |
| `description` | string | Appointment description. |
| `endDate` | string | Appointment end date and time. |
| `fromDate` | string | Appointment start date and time. |
| `hasMultipleEmails` | boolean | Whether multiple attendee emails are associated. |
| `id` | number | Appointment ID. |
| `isAllday` | boolean | Whether the appointment is all day. |
| `location` | string | Appointment location. |
| `outcomeId` | number | Appointment outcome ID. |
| `provider` | string | Appointment provider. |
| `targetables` | array<object> | Related target entities. |
| `targetablesWithEmail` | array<object> | Related target entities with names. |
| `timeZone` | string | Appointment time zone. |
| `title` | string | Appointment title. |
| `updatedAt` | string | Appointment update timestamp. |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /appointments` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-appointments.md) for the provider-specific parameters and requirements.

