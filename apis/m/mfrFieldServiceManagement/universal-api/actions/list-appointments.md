# mfr Field Service Management: List Appointments

Retrieves appointments from mfr Field Service Management.

```
POST https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/list-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mfr Field Service Management `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/list-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mfrFieldServiceManagement/actions/list-appointments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentType": "string",
      "contactId": 1,
      "endDateTime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "serviceRequestId": 1,
      "startDateTime": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentType` | string |  |
| `contactId` | number |  |
| `endDateTime` | date |  |
| `id` | number |  |
| `serviceRequestId` | number |  |
| `startDateTime` | date |  |
| `state` | string |  |
| `type` | string |  |

## Native endpoint

Through the native mfr Field Service Management API, this operation is `GET Appointments` (base URL `https://portal.mobilefieldreport.com/odata`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-appointments.md) for the provider-specific parameters and requirements.

