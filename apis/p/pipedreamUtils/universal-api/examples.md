# Pipedream Utils Universal API Examples

These examples use the MindCloud API key and Pipedream Utils connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Formatting - [Date/Time] Add/Subtract Time

Adds or subtracts time from a date in Pipedream Utils.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/add-subtract-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inputDate": "string",
    "operation": "string",
    "duration": "string",
    "outputFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/add-subtract-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inputDate": "string",
      "operation": "string",
      "duration": "string",
      "outputFormat": "string"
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

See the full [Formatting - [Date/Time] Add/Subtract Time action reference](actions/add-subtract-time.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pipedreamUtils/latest/actions/add-subtract-time).

## Add Files To /tmp

Adds files to /tmp in Pipedream Utils.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/add-files-to-tmp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "files[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/add-files-to-tmp/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "files[]": ["string"]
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
      "": [
        {
          "filename": "Ava Chen",
          "filepath": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Files To /tmp action reference](actions/add-files-to-tmp.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pipedreamUtils/latest/actions/add-files-to-tmp).
