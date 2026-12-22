# RightSignature: Get Sending Request

Retrieves a RightSignature sending request status.

```
POST https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-sending-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RightSignature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-sending-request/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-sending-request/run', {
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
| `id` | string | yes | Sending Request id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "documentTemplateId": "string",
      "id": "string",
      "status": "string",
      "statusMessage": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uploadUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `documentTemplateId` | string |  |
| `id` | string |  |
| `status` | string |  |
| `statusMessage` | string |  |
| `updatedAt` | date |  |
| `uploadUrl` | string |  |

## Native endpoint

Through the native RightSignature API, this operation is `GET /sending_requests/:id` (base URL `https://api.rightsignature.com/public/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sending-request.md) for the provider-specific parameters and requirements.

