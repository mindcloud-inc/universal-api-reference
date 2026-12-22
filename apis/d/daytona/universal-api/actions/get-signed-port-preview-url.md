# Daytona: Get Signed Port Preview URL

Retrieves a signed sandbox port preview URL from Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-signed-port-preview-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-signed-port-preview-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxIdOrName": "Ava Chen",
    "port": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-signed-port-preview-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxIdOrName": "Ava Chen",
      "port": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxIdOrName` | string | yes | ID or name of the sandbox. |
| `port` | number | yes | Port number to get signed preview URL for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "port": 1,
      "sandboxId": "string",
      "token": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `port` | number | Port number of the signed preview URL. |
| `sandboxId` | string | ID of the sandbox. |
| `token` | string | Token of the signed preview URL. |
| `url` | string | Signed preview URL. |

## Native endpoint

Through the native Daytona API, this operation is `GET /sandbox/[:sandboxIdOrName]/ports/[:port]/signed-preview-url` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signed-port-preview-url.md) for the provider-specific parameters and requirements.

