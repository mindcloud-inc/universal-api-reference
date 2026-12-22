# MyMeet.io Universal API Examples

These examples use the MindCloud API key and MyMeet.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Bookings



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myMeetio/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myMeetio/actions/list-bookings/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "agenda": "string",
      "cancelationReason": "string",
      "clientLanguage": "string",
      "countryCode": "string",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "guests": "string",
      "id": 1,
      "meeting": [
        {}
      ],
      "meetingAddress": "string",
      "meetingDate": "2026-05-07T12:00:00.000Z",
      "meetingEndTime": "2026-05-07T12:00:00.000Z",
      "meetingTime": "string",
      "mobileNumber": "string",
      "modeOfCommunication": "string",
      "paymentAmount": "string",
      "paymentMethod": "string",
      "rescheduledAt": "2026-05-07T12:00:00.000Z",
      "serviceDuration": 1,
      "serviceId": 1,
      "serviceTitle": "string",
      "summary": "string",
      "userEmail": "ava@example.com",
      "userId": 1,
      "userName": "Ava Chen",
      "userTimezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Bookings action reference](actions/list-bookings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/myMeetio/latest/actions/list-bookings).
