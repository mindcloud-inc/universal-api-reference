# Cinode: List Project Assignment Tags

Retrieves tags for a project assignment in Cinode.

```
POST https://connect.mindcloud.co/v2/universal/apps/cinode/actions/list-project-assignment-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cinode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cinode/actions/list-project-assignment-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1,
    "projectId": 1,
    "roleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cinode/actions/list-project-assignment-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1,
      "projectId": 1,
      "roleId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | Cinode company identifier. |
| `projectId` | number | yes | Identifier of the project. |
| `roleId` | number | yes | Identifier of the project assignment role. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": 1,
      "id": 1,
      "name": "Ava Chen",
      "seoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | number |  |
| `id` | number |  |
| `name` | string |  |
| `seoId` | string |  |

## Native endpoint

Through the native Cinode API, this operation is `GET /v0.2/companies/:companyId/projects/:projectId/roles/:roleId/tags` (base URL `https://api.cinode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-assignment-tags.md) for the provider-specific parameters and requirements.

