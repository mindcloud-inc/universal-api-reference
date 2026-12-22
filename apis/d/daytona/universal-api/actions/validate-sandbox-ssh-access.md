# Daytona: Validate Sandbox SSH Access

Validates sandbox SSH access in Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/validate-sandbox-ssh-access/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/validate-sandbox-ssh-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "token": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/validate-sandbox-ssh-access/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "token": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | string | yes | SSH access token to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sandboxId": "string",
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sandboxId` | string | ID of the sandbox this SSH access is for. |
| `valid` | boolean | Whether the SSH access token is valid. |

## Native endpoint

Through the native Daytona API, this operation is `GET /sandbox/ssh-access/validate` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-sandbox-ssh-access.md) for the provider-specific parameters and requirements.

