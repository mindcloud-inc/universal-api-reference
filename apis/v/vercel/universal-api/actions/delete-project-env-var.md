# Vercel: Delete Project Env Var

Deletes an existing project environment variable from Vercel.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercel/actions/delete-project-env-var/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/delete-project-env-var/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrName": "prj_1234567890",
    "id": "env_1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/delete-project-env-var/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idOrName": "prj_1234567890",
      "id": "env_1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idOrName` | string | yes | The unique project identifier or the project name Example: `prj_1234567890`. |
| `id` | string | yes | The unique environment variable identifier Example: `env_1234567890`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "id": "string",
      "key": "string",
      "target": [
        "string"
      ],
      "type": "string",
      "updatedAt": 1,
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Environment variable creation timestamp |
| `id` | string | The environment variable identifier |
| `key` | string | The environment variable name |
| `target` | array<string> | The target environments for the variable |
| `type` | string | The removed environment variable type |
| `updatedAt` | number | Environment variable update timestamp |
| `value` | string | The removed environment variable value |

## Native endpoint

Through the native Vercel API, this operation is `DELETE /v9/projects/:idOrName/env/:id` (base URL `https://api.vercel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-project-env-var.md) for the provider-specific parameters and requirements.

