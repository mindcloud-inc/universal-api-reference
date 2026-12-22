# HelpSpace: List Docs Sites

Retrieves docs sites from HelpSpace.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/list-docs-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpSpace `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/list-docs-sites/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/list-docs-sites/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isMultiLingual": 1,
      "isPublic": 1,
      "lastModifiedAt": "2026-05-07T12:00:00.000Z",
      "localeDefault": "string",
      "localesEnabled": [
        "string"
      ],
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `id` | number |  |
| `isMultiLingual` | number |  |
| `isPublic` | number |  |
| `lastModifiedAt` | date |  |
| `localeDefault` | string |  |
| `localesEnabled` | array<string> |  |
| `name` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native HelpSpace API, this operation is `GET /docs/sites` (base URL `https://api.helpspace.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-docs-sites.md) for the provider-specific parameters and requirements.

