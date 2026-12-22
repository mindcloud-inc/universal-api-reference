# Qive: Get CTe Upload Status



```
POST https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-cte-upload-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-cte-upload-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-cte-upload-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Upload request ID returned by the CTe upload endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "invoices": [
        {
          "access_key": "string",
          "status": "string"
        }
      ],
      "request": {
        "request_id": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invoices[].access_key` | string |  |
| `invoices[].status` | string |  |
| `request.request_id` | string |  |
| `request.status` | string |  |

## Native endpoint

Through the native Qive API, this operation is `GET /v1/cte/upload/status` (base URL `https://sandbox-api.arquivei.com.br`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cte-upload-status.md) for the provider-specific parameters and requirements.

