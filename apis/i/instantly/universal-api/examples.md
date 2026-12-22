# Instantly Universal API Examples

These examples use the MindCloud API key and Instantly connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Workspace

Retrieves the current workspace from Instantly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-current-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-current-workspace/run', {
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
      "name": "Ava Chen",
      "owner": "string",
      "planId": "string",
      "planIdLeadfinder": "string",
      "timestampCreated": "string",
      "timestampUpdated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Workspace action reference](actions/get-current-workspace.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instantly/latest/actions/get-current-workspace).

## Activate Campaign

Activates a campaign in Instantly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/activate-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/activate-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "campaign_schedule": {},
      "id": "string",
      "name": "Ava Chen",
      "status": 1,
      "timestamp_updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Activate Campaign action reference](actions/activate-campaign.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instantly/latest/actions/activate-campaign).
