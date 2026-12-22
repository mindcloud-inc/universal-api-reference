# Cloud CLI: Get SSH Credentials

Retrieves SSH credentials for a Cloud CLI environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/get-ssh-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud CLI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/get-ssh-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "46ce370c-f611-40e0-9764-ed0032dc76fa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/get-ssh-credentials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "46ce370c-f611-40e0-9764-ed0032dc76fa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Environment ID. Example: `46ce370c-f611-40e0-9764-ed0032dc76fa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessUrl": "https://example.com",
      "password": "string",
      "sshCommand": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessUrl` | string |  |
| `password` | string |  |
| `sshCommand` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Cloud CLI API, this operation is `GET /environments/:id/credentials` (base URL `https://cloudcli.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ssh-credentials.md) for the provider-specific parameters and requirements.

