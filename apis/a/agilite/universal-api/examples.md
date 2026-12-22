# Agilite Universal API Examples

These examples use the MindCloud API key and Agilite connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Active BPM Steps

Retrieves active BPM steps from Agilite by process key.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-active-bpm-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-active-bpm-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "processKey": "string"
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

See the full [Get Active BPM Steps action reference](actions/get-active-bpm-steps.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agilite/latest/actions/get-active-bpm-steps).

## Assign BPM Role

Assigns a role to a BPM record in Agilite.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/assign-bpm-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bpmRecordId": "string",
    "currentUser": "string",
    "roleName": "Ava Chen",
    "responsibleUsers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/assign-bpm-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bpmRecordId": "string",
      "currentUser": "string",
      "roleName": "Ava Chen",
      "responsibleUsers": "string"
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

See the full [Assign BPM Role action reference](actions/assign-bpm-role.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agilite/latest/actions/assign-bpm-role).
