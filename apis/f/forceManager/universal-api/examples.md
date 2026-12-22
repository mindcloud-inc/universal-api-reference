# ForceManager Universal API Examples

These examples use the MindCloud API key and ForceManager connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Read Activities

Retrieves activities from your ForceManager account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-activities/run', {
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
      "accountId": 1,
      "activityDateTime": "2026-05-07T12:00:00.000Z",
      "comment": "string",
      "contactId": 1,
      "id": 1,
      "isCheckin": true,
      "salesRepId": 1
    }
  ],
  "meta": {}
}
```

See the full [Read Activities action reference](actions/read-activities.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/forceManager/latest/actions/read-activities).

## Create Activity

Creates a new activity in ForceManager.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityDateTime": "2026-05-07T12:00:00.000Z",
    "salesRepId": 1,
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityDateTime": "2026-05-07T12:00:00.000Z",
      "salesRepId": 1,
      "accountId": 1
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
      "accountId": 1,
      "activityDateTime": "2026-05-07T12:00:00.000Z",
      "comment": "string",
      "contactId": 1,
      "id": 1,
      "isCheckin": true,
      "salesRepId": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Activity action reference](actions/create-activity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/forceManager/latest/actions/create-activity).
