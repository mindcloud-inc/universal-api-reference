# DocuPipe: Deregister an Endpoint

Deletes a webhook endpoint from DocuPipe.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/deregister-an-endpoint/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/deregister-an-endpoint/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/deregister-an-endpoint/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endpointId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endpointId` | string | yes | The ID which identifies the webhook endpoint |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | The webhook endpoint was successfully deleted |

## Native endpoint

Through the native DocuPipe API, this operation is `POST /webhook/delete-endpoint` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/deregister-an-endpoint.md) for the provider-specific parameters and requirements.

