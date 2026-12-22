# Swarm: Refresh Profile

Refreshes a profile in Swarm by LinkedIn username.

```
POST https://connect.mindcloud.co/v2/universal/apps/swarm/actions/refresh-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swarm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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



## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | string |  |
| `certifications` | array<object> |  |
| `current_company_name` | string |  |
| `current_company_website` | string |  |
| `current_location` | string |  |
| `current_title` | string |  |
| `education` | array<object> |  |
| `experience` | array<object> |  |
| `full_name` | string |  |
| `headline` | string |  |
| `id` | string |  |
| `last_refresh_at` | string |  |
| `linkedin_url` | string |  |
| `skills` | array<string> |  |
| `social_media` | array<object> |  |

## Native endpoint

Through the native Swarm API, this operation is `GET /v2/profiles/fetch/refresh` (base URL `https://bee.theswarm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/refresh-profile.md) for the provider-specific parameters and requirements.

