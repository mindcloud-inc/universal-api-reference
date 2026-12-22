# Qive: Get DACTe-OS



```
POST https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-dacte-os/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-dacte-os/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-dacte-os/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessKey` | string | yes | CTe-OS access key for the DACTe-OS PDF. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_key": "string",
      "encoded_pdf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_key` | string |  |
| `encoded_pdf` | string |  |

## Native endpoint

Through the native Qive API, this operation is `GET /v1/cte-os/dacteos` (base URL `https://sandbox-api.arquivei.com.br`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dacte-os.md) for the provider-specific parameters and requirements.

