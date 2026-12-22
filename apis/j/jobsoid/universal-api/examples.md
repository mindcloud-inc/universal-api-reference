# Jobsoid Universal API Examples

These examples use the MindCloud API key and Jobsoid connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get job

Retrieves a published job from Jobsoid.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/get-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "130458"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/get-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "130458"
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
      "applyUrl": "https://example.com",
      "attributes": [
        {}
      ],
      "closingDate": "2026-05-07T12:00:00.000Z",
      "code": "string",
      "company": "string",
      "department": {},
      "description": "string",
      "division": [
        {}
      ],
      "experience": "string",
      "function": {},
      "hostedUrl": "https://example.com",
      "id": 1,
      "industry": "string",
      "location": {},
      "positions": 1,
      "postedDate": "2026-05-07T12:00:00.000Z",
      "salary": "string",
      "slug": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get job action reference](actions/get-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/jobsoid/latest/actions/get-job).
