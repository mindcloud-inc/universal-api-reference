# profileAPI Universal API Examples

These examples use the MindCloud API key and profileAPI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Company Find Jobs

Retrieves company search jobs from profileAPI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run', {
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
      "error": {
        "code": 1,
        "message": "string"
      },
      "jobId": "string",
      "progress": 1,
      "requestedAt": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Company Find Jobs action reference](actions/list-company-find-jobs.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/profileAPI/latest/actions/list-company-find-jobs).

## Create Company Find Job

Creates a company search job in profileAPI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/create-company-find-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/create-company-find-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": "[object Object]"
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
      "jobId": "string",
      "jobUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Company Find Job action reference](actions/create-company-find-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/profileAPI/latest/actions/create-company-find-job).
