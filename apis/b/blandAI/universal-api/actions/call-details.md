# Bland AI: Call Details

Retrieves call details from your Bland AI account.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/call-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/call-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/call-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "callId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analysis": {},
      "call_id": "string",
      "citations": [
        {}
      ],
      "completed": true,
      "created_at": "string",
      "pathway_id": "string",
      "price": 1,
      "queue_status": "string",
      "recording_url": "https://example.com",
      "summary": "string",
      "transcripts": [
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
| `analysis` | object |  |
| `call_id` | string |  |
| `citations` | array<object> |  |
| `completed` | boolean |  |
| `created_at` | string |  |
| `pathway_id` | string |  |
| `price` | number |  |
| `queue_status` | string |  |
| `recording_url` | string |  |
| `summary` | string |  |
| `transcripts` | array<object> |  |

## Native endpoint

Through the native Bland AI API, this operation is `GET /v1/calls/{call_id}` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/call-details.md) for the provider-specific parameters and requirements.

