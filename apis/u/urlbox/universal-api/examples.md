# Urlbox Universal API Examples

These examples use the MindCloud API key and Urlbox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Render Status

Retrieves the status of a render from Urlbox.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlbox/actions/check-render-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "renderId": "250ea007-552c-4555-ba2b-ef1c73e18be2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlbox/actions/check-render-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "renderId": "250ea007-552c-4555-ba2b-ef1c73e18be2"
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
      "bandwidth": 1,
      "queueTime": 1,
      "reason": "string",
      "renderId": "string",
      "renderTime": 1,
      "renderUrl": "https://example.com",
      "size": 1,
      "status": "string",
      "statusUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Check Render Status action reference](actions/check-render-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/urlbox/latest/actions/check-render-status).

## Create Asynchronous Render

Creates an asynchronous render in Urlbox.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlbox/actions/create-asynchronous-render/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlbox/actions/create-asynchronous-render/run', {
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
      "renderId": "string",
      "status": "string",
      "statusUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Asynchronous Render action reference](actions/create-asynchronous-render.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/urlbox/latest/actions/create-asynchronous-render).
