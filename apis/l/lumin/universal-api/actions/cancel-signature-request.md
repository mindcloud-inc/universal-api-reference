# Lumin: Cancel Signature Request



```
POST https://connect.mindcloud.co/v2/universal/apps/lumin/actions/cancel-signature-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lumin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lumin/actions/cancel-signature-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lumin/actions/cancel-signature-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `signatureRequestId` | string | yes | ID of the signature request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "signatureRequestId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `signatureRequestId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Lumin API, this operation is `PUT /signature_request/cancel/:signature_request_id` (base URL `https://api.luminpdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-signature-request.md) for the provider-specific parameters and requirements.

