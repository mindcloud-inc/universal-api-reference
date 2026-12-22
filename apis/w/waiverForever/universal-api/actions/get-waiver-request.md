# WaiverForever: Get Waiver Request

Retrieves a waiver request from WaiverForever.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "waiverRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "waiverRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeWaivers` | boolean | no | Include submitted waivers in the response. |
| `waiverRequestId` | string | yes | Waiver request group identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedCount": 1,
      "contactInfo": "string",
      "datetime": 1,
      "id": "string",
      "name": "Ava Chen",
      "note": "string",
      "requestLink": "https://example.com",
      "size": 1,
      "status": "string",
      "submittedCount": 1,
      "templateId": "string",
      "type": "string",
      "waivers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedCount` | number | Number of accepted request slots. |
| `contactInfo` | string | Contact information stored on the request. |
| `datetime` | number | Created timestamp. |
| `id` | string | Waiver request identifier. |
| `name` | string | Waiver request name. |
| `note` | string | Waiver request note. |
| `requestLink` | string | Share link for the waiver request. |
| `size` | number | Number of recipients in the request group. |
| `status` | string | Waiver request status. |
| `submittedCount` | number | Number of submitted waivers. |
| `templateId` | string | Template used for the waiver request. |
| `type` | string | Waiver request type. |
| `waivers` | array<object> | Waivers submitted into this request group. |

## Native endpoint

Through the native WaiverForever API, this operation is `GET /openapi/v2/waiverRequest/:waiver_request_id` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-waiver-request.md) for the provider-specific parameters and requirements.

