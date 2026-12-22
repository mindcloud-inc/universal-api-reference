# Bulldog-WP: List templates

Retrieves templates from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-templates/run', {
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
      "category": "string",
      "codeExpirationMinutes": 1,
      "id": "string",
      "language": "string",
      "name": "Ava Chen",
      "parameterFormat": "string",
      "permission": 1,
      "rejectedReason": "string",
      "status": "string",
      "subCategory": "string",
      "templateId": "string",
      "waba": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `codeExpirationMinutes` | number |  |
| `id` | string |  |
| `language` | string |  |
| `name` | string |  |
| `parameterFormat` | string |  |
| `permission` | number |  |
| `rejectedReason` | string |  |
| `status` | string |  |
| `subCategory` | string |  |
| `templateId` | string |  |
| `waba` | string |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /waba/templates` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-templates.md) for the provider-specific parameters and requirements.

