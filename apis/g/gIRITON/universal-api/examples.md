# GIRITON Universal API Examples

These examples use the MindCloud API key and GIRITON connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Attendance Activities

Retrieves available attendance activities from GIRITON.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-activities/run', {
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
      "canBePlanned": true,
      "canBeRequested": true,
      "color": "string",
      "counted": true,
      "dailyDataType": "string",
      "dataType": "string",
      "departments": [
        {}
      ],
      "description": "string",
      "displayStart": true,
      "displayStop": true,
      "entryTimestamp": "2026-05-07T12:00:00.000Z",
      "guid": "string",
      "id": "string",
      "mark": "string",
      "monthlyDataType": "string",
      "name": "Ava Chen",
      "number": "string",
      "renamedStart": "Ava Chen",
      "renamedStop": "Ava Chen",
      "selectStartTimes": [
        "string"
      ],
      "selectStopTimes": [
        "string"
      ],
      "shortcut": "string",
      "startColor": "string",
      "startIcon": "string",
      "stopColor": "string",
      "stopIcon": "string",
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Attendance Activities action reference](actions/list-attendance-activities.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gIRITON/latest/actions/list-attendance-activities).

## Add Vacation

Creates a new vacation entry in GIRITON.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/add-vacation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "string",
    "dateTo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/add-vacation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "string",
      "dateTo": "string"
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
      "count": 1,
      "entries": [
        {}
      ],
      "newestTimestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Add Vacation action reference](actions/add-vacation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gIRITON/latest/actions/add-vacation).
