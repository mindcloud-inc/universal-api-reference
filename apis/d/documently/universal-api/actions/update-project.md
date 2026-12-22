# Documently: Update Project

Updates an existing project in Documently.

```
POST https://connect.mindcloud.co/v2/universal/apps/documently/actions/update-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documently `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documently/actions/update-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documently/actions/update-project/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `defaultLanguage` | string | no | Default project language. |
| `name` | string | no | Project name. |
| `projectId` | string | no | The project id. |
| `publicUrl` | boolean | no | Whether the project has a public URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "@id": "string",
      "@type": "string",
      "defaultLanguage": "string",
      "hash": "string",
      "id": "string",
      "languages": [
        "string"
      ],
      "metadata": {},
      "name": "Ava Chen",
      "organization": "string",
      "publicUrl": true,
      "roles": [
        "string"
      ],
      "sortOrder": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@id` | string |  |
| `@type` | string |  |
| `defaultLanguage` | string |  |
| `hash` | string |  |
| `id` | string |  |
| `languages` | array<string> |  |
| `metadata` | object |  |
| `name` | string |  |
| `organization` | string |  |
| `publicUrl` | boolean |  |
| `roles` | array<string> |  |
| `sortOrder` | array<string> |  |

## Native endpoint

Through the native Documently API, this operation is `PATCH /projects/:projectId` (base URL `https://app.documently.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project.md) for the provider-specific parameters and requirements.

