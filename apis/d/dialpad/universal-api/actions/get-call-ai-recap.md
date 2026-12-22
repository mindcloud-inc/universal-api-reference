# Dialpad: Get Call AI Recap

Retrieves an AI recap for a Dialpad call.

```
POST https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/get-call-ai-recap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dialpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/get-call-ai-recap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/get-call-ai-recap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The call's id. |
| `summary_format` | string | no | The format of the summary to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionItems": [
        {}
      ],
      "callId": "string",
      "dateCreated": 1,
      "dateModified": 1,
      "disposition": {},
      "isInternalCall": true,
      "purposes": [
        {}
      ],
      "source": "string",
      "summary": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionItems` | array<object> | Action items extracted from the call. |
| `callId` | string | The ID of the call for which the AI recap was generated. |
| `dateCreated` | number | When the AI recap was created, in milliseconds. |
| `dateModified` | number | When the AI recap was last modified, in milliseconds. |
| `disposition` | object | Disposition content for the call. |
| `isInternalCall` | boolean | Whether the call was internal. |
| `purposes` | array<object> | Purpose items extracted from the call. |
| `source` | string | The language model source. |
| `summary` | object | The summary content in the requested format. |

## Native endpoint

Through the native Dialpad API, this operation is `GET /call/:id/ai_recap` (base URL `https://dialpad.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-ai-recap.md) for the provider-specific parameters and requirements.

