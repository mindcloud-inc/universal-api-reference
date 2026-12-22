# Kite Suite: Update a sequence by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-sequence-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-sequence-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "body": {},
    "subject": "string",
    "nextMessage": "string",
    "attachments[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-sequence-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "body": {},
      "subject": "string",
      "nextMessage": "string",
      "attachments[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the sequence to update. |
| `body` | object | yes | Request body |
| `subject` | string | yes | The subject of the sequence. |
| `nextMessage` | string | yes | The next message in the sequence (if any). |
| `attachments[]` | array | yes | List of attachment URLs or IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object | Details of the updated sequence. |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/campaign/sequence/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-sequence-by-id.md) for the provider-specific parameters and requirements.

