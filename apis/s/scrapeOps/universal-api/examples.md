# ScrapeOps Universal API Examples

These examples use the MindCloud API key and ScrapeOps connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Browser Headers

Retrieves fake browser headers from ScrapeOps.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run', {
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
      "accept": "string",
      "acceptEncoding": "string",
      "acceptLanguage": "string",
      "secChUa": "string",
      "secChUaMobile": "string",
      "secChUaPlatform": "string",
      "secFetchDest": "string",
      "secFetchMode": "string",
      "secFetchSite": "string",
      "secFetchUser": "string",
      "upgradeInsecureRequests": "string",
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Browser Headers action reference](actions/list-browser-headers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scrapeOps/latest/actions/list-browser-headers).

## Create Scheduled Job

Creates a scheduled job in ScrapeOps.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/create-scheduled-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serverId": 1,
    "serverSpiderId": 1,
    "cronToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/create-scheduled-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serverId": 1,
      "serverSpiderId": 1,
      "cronToken": "string"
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

See the full [Create Scheduled Job action reference](actions/create-scheduled-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scrapeOps/latest/actions/create-scheduled-job).
