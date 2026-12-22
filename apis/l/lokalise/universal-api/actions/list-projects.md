# Lokalise: List Projects

Retrieves projects from Lokalise.

```
POST https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lokalise `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "baseLanguageIso": "string",
      "createdAt": "string",
      "createdByEmail": "ava@example.com",
      "description": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "projectType": "string",
      "teamId": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseLanguageIso` | string |  |
| `createdAt` | string |  |
| `createdByEmail` | string |  |
| `description` | string |  |
| `name` | string |  |
| `projectId` | string |  |
| `projectType` | string |  |
| `teamId` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native Lokalise API, this operation is `GET /projects` (base URL `https://api.lokalise.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

