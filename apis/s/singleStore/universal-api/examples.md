# SingleStore Universal API Examples

These examples use the MindCloud API key and SingleStore connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Schedule Settings

Retrieves schedule settings from SingleStore.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-schedule-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/get-schedule-settings/run', {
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
      "duration": 1,
      "isScheduled": true,
      "offset": 1,
      "type": "string",
      "weekFlags": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Schedule Settings action reference](actions/get-schedule-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/singleStore/latest/actions/get-schedule-settings).

## Execute an Operation in Ingest

Executes an ingest operation in SingleStore.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/execute-an-operation-in-ingest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operation": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/execute-an-operation-in-ingest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "operation": "string"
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
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Execute an Operation in Ingest action reference](actions/execute-an-operation-in-ingest.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/singleStore/latest/actions/execute-an-operation-in-ingest).
