# Signaturit: Get Signature

Retrieves a signature from Signaturit.

```
POST https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-signature/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Signaturit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-signature/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "389850f6-88fc-4cdc-8318-da4f5b538a19"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-signature/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "389850f6-88fc-4cdc-8318-da4f5b538a19"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Signature request identifier. Example: `389850f6-88fc-4cdc-8318-da4f5b538a19`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "documents": [
        {
          "created_at": "string",
          "email": "ava@example.com",
          "events": [
            {
              "created_at": "string",
              "reason": "string",
              "type": "string"
            }
          ],
          "file": {
            "name": "Ava Chen",
            "pages": 1,
            "size": 1
          },
          "id": "string",
          "name": "Ava Chen",
          "status": "string"
        }
      ],
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `documents[].created_at` | string |  |
| `documents[].email` | string |  |
| `documents[].events[].created_at` | string |  |
| `documents[].events[].reason` | string |  |
| `documents[].events[].type` | string |  |
| `documents[].file.name` | string |  |
| `documents[].file.pages` | number |  |
| `documents[].file.size` | number |  |
| `documents[].id` | string |  |
| `documents[].name` | string |  |
| `documents[].status` | string |  |
| `id` | string |  |

## Native endpoint

Through the native Signaturit API, this operation is `GET /signatures/:id.json` (base URL `https://api.sandbox.signaturit.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signature.md) for the provider-specific parameters and requirements.

