# Leiga: Get Project by Project Key

Retrieves a project from Leiga by project key.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-project-by-project-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-project-by-project-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-project-by-project-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectKey` | string | yes | Project Key |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": 1,
      "avatar": 1,
      "createBy": 1,
      "createTime": 1,
      "description": "string",
      "id": 1,
      "leader": "string",
      "leaderId": 1,
      "projectCategory": 1,
      "projectKey": "string",
      "projectName": "Ava Chen",
      "status": 1,
      "updateTime": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | number | Archived flag. |
| `avatar` | number | Project avatar ID. |
| `createBy` | number | Project creator ID. |
| `createTime` | number | Creation timestamp. |
| `description` | string | Project description. |
| `id` | number | Project ID. |
| `leader` | string | Project leader name. |
| `leaderId` | number | Project leader ID. |
| `projectCategory` | number | Project category ID. |
| `projectKey` | string | Project key. |
| `projectName` | string | Project name. |
| `status` | number | Project status. |
| `updateTime` | number | Last update timestamp. |
| `url` | string | Project URL. |

## Native endpoint

Through the native Leiga API, this operation is `GET /project/get-by-project-key` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-by-project-key.md) for the provider-specific parameters and requirements.

