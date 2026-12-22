# Meisterplan Universal API Examples

These examples use the MindCloud API key and Meisterplan connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Scenarios

Retrieves a list of scenarios from Meisterplan.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-scenarios/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-scenarios/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Scenarios action reference](actions/list-scenarios.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/meisterplan/latest/actions/list-scenarios).

## Create Milestone

Creates a new milestone in Meisterplan.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/create-milestone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scenarioId": "string",
    "projectId": "string",
    "name": "Ava Chen",
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/create-milestone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scenarioId": "string",
      "projectId": "string",
      "name": "Ava Chen",
      "date": "string"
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
      "date": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "projectPhase": {
        "name": "Ava Chen"
      },
      "status": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Create Milestone action reference](actions/create-milestone.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/meisterplan/latest/actions/create-milestone).
