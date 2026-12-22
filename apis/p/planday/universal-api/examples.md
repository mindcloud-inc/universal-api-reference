# Planday Universal API Examples

These examples use the MindCloud API key and Planday connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Portal Information

Retrieves basic portal details from Planday.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run', {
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
      "aliases": [
        "string"
      ],
      "companyName": "Ava Chen",
      "country": "string",
      "id": 1,
      "maxDepartments": 1,
      "name": "Ava Chen",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Portal Information action reference](actions/get-portal-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/planday/latest/actions/get-portal-information).

## Assign Shift

Assigns an employee to a shift in Planday.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/assign-shift/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shiftId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/assign-shift/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shiftId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Assign Shift action reference](actions/assign-shift.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/planday/latest/actions/assign-shift).
