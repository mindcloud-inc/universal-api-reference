# Bland AI: Send Call Using Pathways (Simple)

Creates a pathway-based call in Bland AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/send-call-using-pathways-simple/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/send-call-using-pathways-simple/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "string",
    "pathwayId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/send-call-using-pathways-simple/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "string",
      "pathwayId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumber` | string | yes |  |
| `pathwayId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "call_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `call_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bland AI API, this operation is `POST /v1/calls` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-call-using-pathways-simple.md) for the provider-specific parameters and requirements.

