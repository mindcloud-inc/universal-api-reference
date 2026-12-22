# Verificaremails: Get Email Batch Status

Retrieves an email batch validation status from Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "6453963"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "6453963"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Batch request ID returned when the email batch validation was created. Example: `6453963`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": {},
      "dateCreated": "string",
      "dateUpdated": "string",
      "download": "https://example.com",
      "items": {},
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | object | Billed and unbilled credits for the processed email batch. |
| `dateCreated` | string | Provider-reported batch creation timestamp. |
| `dateUpdated` | string | Provider-reported batch update timestamp. |
| `download` | string | Download URL for the completed batch results when available. |
| `items` | object | Batch item counts grouped by total, processed, and pending items. |
| `name` | string | Uploaded file name associated with the batch request. |
| `status` | string | Current provider processing status for the email batch request. |

## Native endpoint

Through the native Verificaremails API, this operation is `GET /email/status/{{requestId}}` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-batch-status.md) for the provider-specific parameters and requirements.

