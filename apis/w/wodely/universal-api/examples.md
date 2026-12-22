# Wodely Universal API Examples

These examples use the MindCloud API key and Wodely connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Drivers



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-drivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-drivers/run', {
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
      "address": "string",
      "businessNumber": "string",
      "capacity": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "isOnDuty": 1,
      "lastName": "Chen",
      "numActiveTask": 1,
      "phoneNumber": "string",
      "position": "string",
      "profileImage": "string",
      "skills": "string",
      "statusDesc": "string",
      "statusId": 1,
      "teamName": "Ava Chen",
      "telephone": "string",
      "timeZone": "string",
      "transportDesc": "string",
      "transportLicensePlate": "string",
      "transportTypeId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Drivers action reference](actions/list-drivers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wodely/latest/actions/list-drivers).

## Assign Tasks to Driver in Batch



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/assign-tasks-to-driver-in-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assignments[].taskGuid": "DD2A6408A6",
    "assignments[].driverUserId": "driver@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wodely/actions/assign-tasks-to-driver-in-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assignments[].taskGuid": "DD2A6408A6",
      "assignments[].driverUserId": "driver@example.com"
    }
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
      "data": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Assign Tasks to Driver in Batch action reference](actions/assign-tasks-to-driver-in-batch.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wodely/latest/actions/assign-tasks-to-driver-in-batch).
