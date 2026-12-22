# DeployHQ: Get Latest Revision

Retrieves the latest repository revision from DeployHQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/get-latest-revision/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeployHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/get-latest-revision/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/get-latest-revision/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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
| `branch` | string | no | The branch name to get the latest revision for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `update` | boolean | no | Set to 1 to update the repository before getting the latest revision. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ref": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ref` | string |  |

## Native endpoint

Through the native DeployHQ API, this operation is `GET /projects/:project_id/repository/latest_revision` (base URL `https://{{credentials.account}}.deployhq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-revision.md) for the provider-specific parameters and requirements.

