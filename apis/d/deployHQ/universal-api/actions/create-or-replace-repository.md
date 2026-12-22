# DeployHQ: Create Or Replace Repository

Creates or replaces the repository in DeployHQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/create-or-replace-repository/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeployHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/create-or-replace-repository/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "repository": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/create-or-replace-repository/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "repository": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The identifier or permalink of the project. |
| `repository` | object | yes | Repository payload. DeployHQ accepts fields such as url, scm_type, protocol, username, password, branch, port, root_path, hosting_service_type, and manual_config. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branch": "string",
      "cached": true,
      "hosting_service": {},
      "port": 1,
      "scm_type": "string",
      "url": "https://example.com",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branch` | string |  |
| `cached` | boolean |  |
| `hosting_service` | object |  |
| `port` | number |  |
| `scm_type` | string |  |
| `url` | string |  |
| `username` | string |  |

## Native endpoint

Through the native DeployHQ API, this operation is `POST /projects/:project_id/repository` (base URL `https://{{credentials.account}}.deployhq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-replace-repository.md) for the provider-specific parameters and requirements.

