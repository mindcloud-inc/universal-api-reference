# Company URL Finder Universal API Examples

These examples use the MindCloud API key and Company URL Finder connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Company Query to LinkedIn URL

Finds a company's LinkedIn URL in Company URL Finder.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
      "exists": true,
      "linkedinUrl": "https://example.com",
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

See the full [Company Query to LinkedIn URL action reference](actions/company-query-to-linkedin-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/companyURLFinder/latest/actions/company-query-to-linkedin-url).
