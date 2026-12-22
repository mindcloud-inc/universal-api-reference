# Socket Universal API Examples

These examples use the MindCloud API key and Socket connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Quota

Retrieves current API quota details from Socket.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-quota/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-quota/run', {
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
      "maxQuota": 1,
      "nextWindowRefresh": "string",
      "quota": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Quota action reference](actions/get-quota.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/socket/latest/actions/get-quota).

## Associate Repository Label

Associates a repository label with a Socket repository.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/associate-repository-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "labelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/associate-repository-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "labelId": "string"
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Associate Repository Label action reference](actions/associate-repository-label.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/socket/latest/actions/associate-repository-label).
