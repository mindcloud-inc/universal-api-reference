# Viqeo: Create Project User

Creates a new project user in Viqeo.

```
POST https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/create-project-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viqeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/create-project-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "email": "ava@example.com",
    "locale": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viqeo/actions/create-project-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "email": "ava@example.com",
      "locale": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project identifier from the path. |
| `email` | string | yes | User email address. |
| `locale` | string | yes | User locale, for example en. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viqeo API returns.

## Native endpoint

Through the native Viqeo API, this operation is `PUT /media-platform/v1/project/:projectId/user` (base URL `https://api.viqeo.tv`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project-user.md) for the provider-specific parameters and requirements.

