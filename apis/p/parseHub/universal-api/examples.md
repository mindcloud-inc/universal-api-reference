# ParseHub Universal API Examples

These examples use the MindCloud API key and ParseHub connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/list-projects/run', {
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
      "projects": [
        {
          "lastReadyRun": {
            "runToken": "string"
          },
          "lastRun": {
            "runToken": "string"
          },
          "mainSite": "string",
          "mainTemplate": "string",
          "optionsJson": "string",
          "title": "string",
          "token": "string"
        }
      ],
      "totalProjects": 1
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/parseHub/latest/actions/list-projects).

## Cancel Run



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/cancel-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/cancel-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runToken": "string"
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
      "dataReady": true,
      "endTime": "string",
      "md5sum": "string",
      "pages": 1,
      "projectToken": "string",
      "runToken": "string",
      "startTemplate": "string",
      "startTime": "string",
      "startUrl": "https://example.com",
      "startValue": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Run action reference](actions/cancel-run.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/parseHub/latest/actions/cancel-run).
