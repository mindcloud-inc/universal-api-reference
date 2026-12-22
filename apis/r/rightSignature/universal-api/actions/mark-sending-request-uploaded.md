# RightSignature: Mark Sending Request Uploaded

Marks a RightSignature sending request upload as complete.

```
POST https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/mark-sending-request-uploaded/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RightSignature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/mark-sending-request-uploaded/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/mark-sending-request-uploaded/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Sending Request ID |
| `prepareDocument` | boolean | no | Whether the document should be sent or an url to be returned for preparing the document |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "documentPreparationUrl": "https://example.com",
      "documentTemplateId": "string",
      "id": "string",
      "status": "string",
      "statusMessage": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `documentPreparationUrl` | string |  |
| `documentTemplateId` | string |  |
| `id` | string |  |
| `status` | string |  |
| `statusMessage` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native RightSignature API, this operation is `POST /sending_requests/:id/uploaded` (base URL `https://api.rightsignature.com/public/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-sending-request-uploaded.md) for the provider-specific parameters and requirements.

