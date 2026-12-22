# eTermin: List Deleted Appointments

Retrieves deleted appointments from eTermin.

```
POST https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-deleted-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eTermin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-deleted-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-deleted-appointments/run', {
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
| `start` | date | no | Start day when appointment(s) got deleted. Format: yyyy-mm-dd. It will return a list with all appointments that are between start and end |
| `end` | date | no | End day when appointment(s) got deleted. Format: yyyy-mm-dd. It will return a list with all appointments there are between start and end |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": 1,
      "calendarid": 1,
      "calendarName": "Ava Chen",
      "customerNumber": "string",
      "deletedBy": "string",
      "email": "ava@example.com",
      "endDateTime": "string",
      "endDateTimeUtc": "string",
      "externalId": "string",
      "firstName": "Ava",
      "lastName": "Chen",
      "notes": "string",
      "phone": "string",
      "rc": 1,
      "servicesText": "string",
      "startDateTime": "string",
      "startDateTimeUtc": "string",
      "timeStamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | number |  |
| `calendarid` | number |  |
| `calendarName` | string |  |
| `customerNumber` | string |  |
| `deletedBy` | string |  |
| `email` | string |  |
| `endDateTime` | string |  |
| `endDateTimeUtc` | string |  |
| `externalId` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `rc` | number |  |
| `servicesText` | string |  |
| `startDateTime` | string |  |
| `startDateTimeUtc` | string |  |
| `timeStamp` | string |  |

## Native endpoint

Through the native eTermin API, this operation is `GET /api/appointmentdeleted` (base URL `https://www.etermin.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deleted-appointments.md) for the provider-specific parameters and requirements.

