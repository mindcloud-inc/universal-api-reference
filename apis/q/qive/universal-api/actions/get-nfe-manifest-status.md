# Qive: Get NFe Manifest Status



```
POST https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-nfe-manifest-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-nfe-manifest-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-nfe-manifest-status/run', {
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
| `accessKeys` | string | no | NFe access keys to check manifest status for. |
| `requestIds` | string | no | Manifest request IDs to check status for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_key": "string",
      "code": 1,
      "status": {
        "code": 1,
        "message": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_key` | string |  |
| `code` | number |  |
| `status.code` | number |  |
| `status.message` | string |  |

## Native endpoint

Through the native Qive API, this operation is `GET /v1/nfe/manifest/status` (base URL `https://sandbox-api.arquivei.com.br`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-nfe-manifest-status.md) for the provider-specific parameters and requirements.

