# Kalent Universal API Examples

These examples use the MindCloud API key and Kalent connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Talents



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kalent/actions/search-talents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kalent/actions/search-talents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters[]": [{}]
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
      "certifications": [
        {}
      ],
      "city": "string",
      "country": "string",
      "currentOrganization": {},
      "educations": [
        {}
      ],
      "experiences": [
        {}
      ],
      "firstname": "Ava",
      "gender": "string",
      "headline": "string",
      "id": "string",
      "interests": [
        "string"
      ],
      "jobTitle": "string",
      "languages": [
        {}
      ],
      "lastname": "Chen",
      "linkedinUrl": "https://example.com",
      "photoUrl": "https://example.com",
      "skills": [
        "string"
      ],
      "state": "string",
      "summary": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Talents action reference](actions/search-talents.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kalent/latest/actions/search-talents).
