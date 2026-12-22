# Ashby Job Postings Universal API Examples

These examples use the MindCloud API key and Ashby Job Postings connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Published Job Postings

Retrieves published job postings from a specific Ashby job board.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ashbyJobPostings/actions/list-published-job-postings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_board_name": "Ashby"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ashbyJobPostings/actions/list-published-job-postings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_board_name": "Ashby"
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
      "apiVersion": "string",
      "jobs": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Published Job Postings action reference](actions/list-published-job-postings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ashbyJobPostings/latest/actions/list-published-job-postings).
