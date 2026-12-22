# Carbone.io: List Templates

Retrieves templates from Carbone.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Carbone.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/list-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/list-templates/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | no | Filter results to templates in one category. |
| `id` | string | no | Filter results to one Carbone template ID. |
| `includeVersions` | boolean | no | Include all versions for a specific template ID. |
| `origin` | number | no | Filter by template upload origin: 0 for API uploads or 1 for Studio uploads. |
| `search` | string | no | Search template names, template IDs, or version IDs. |
| `versionId` | string | no | Filter results to one template version ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "comment": "string",
      "createdAt": 1,
      "deployedAt": 1,
      "expireAt": 1,
      "id": "string",
      "name": "Ava Chen",
      "origin": 1,
      "size": 1,
      "tags": [
        "string"
      ],
      "type": "string",
      "versionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Template category. |
| `comment` | string | Template comment. |
| `createdAt` | number | UTC Unix timestamp when the version was created. |
| `deployedAt` | number | UTC Unix timestamp of the deployed version. |
| `expireAt` | number | UTC Unix timestamp when the version expires. |
| `id` | string | Template ID. |
| `name` | string | Template name. |
| `origin` | number | Upload origin: 0 API, 1 Studio. |
| `size` | number | Template file size in bytes. |
| `tags` | array<string> | Template tags. |
| `type` | string | Template file type. |
| `versionId` | string | Version ID for the specific template revision. |

## Native endpoint

Through the native Carbone.io API, this operation is `GET /templates` (base URL `https://api.carbone.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

