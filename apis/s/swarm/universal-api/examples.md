# Swarm Universal API Examples

These examples use the MindCloud API key and Swarm connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Refresh Profile

Refreshes a profile in Swarm by LinkedIn username.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swarm/actions/refresh-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swarm/actions/refresh-profile/run', {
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
      "about": "string",
      "certifications": [
        {}
      ],
      "current_company_name": "Ava Chen",
      "current_company_website": "string",
      "current_location": "string",
      "current_title": "string",
      "education": [
        {}
      ],
      "experience": [
        {}
      ],
      "full_name": "Ava Chen",
      "headline": "string",
      "id": "string",
      "last_refresh_at": "string",
      "linkedin_url": "https://example.com",
      "skills": [
        "string"
      ],
      "social_media": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Refresh Profile action reference](actions/refresh-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/swarm/latest/actions/refresh-profile).
