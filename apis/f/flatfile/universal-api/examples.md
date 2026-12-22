# Flatfile Universal API Examples

These examples use the MindCloud API key and Flatfile connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Environments

Retrieves a list of environments from Flatfile.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/list-environments/run', {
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
      "data": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

See the full [List Environments action reference](actions/list-environments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flatfile/latest/actions/list-environments).

## Acknowledge Job

Acknowledges a specific job in Flatfile.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/acknowledge-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "us_job_mindcloud_flatfile"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/acknowledge-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "us_job_mindcloud_flatfile"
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
      "data": {}
    }
  ],
  "meta": {}
}
```

See the full [Acknowledge Job action reference](actions/acknowledge-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flatfile/latest/actions/acknowledge-job).
