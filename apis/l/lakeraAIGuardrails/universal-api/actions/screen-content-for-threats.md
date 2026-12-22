# Lakera AI Guardrails: Screen Content for Threats



```
POST https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/screen-content-for-threats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lakera AI Guardrails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/screen-content-for-threats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/screen-content-for-threats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messages[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messages[]` | array<object> | yes | Messages comprising the LLM interaction history in OpenAI Chat Completions format. |
| `projectId` | string | no | Optional Lakera project ID. If omitted, Lakera uses the Guard default policy. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payload` | boolean | no | Return detected PII, profanity, or custom regex match locations when available. |
| `breakdown` | boolean | no | Return the detector breakdown used for the flagging decision. |
| `metadata` | object | no | Optional request metadata such as user or session identifiers. |
| `devInfo` | boolean | no | Return Lakera Guard build information when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "breakdown": [
        {}
      ],
      "devInfo": {},
      "flagged": true,
      "metadata": {
        "requestUuid": "string"
      },
      "payload": [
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
| `breakdown` | array<object> | Detector breakdown when requested. |
| `devInfo` | object | Lakera Guard build information when requested. |
| `flagged` | boolean | Whether threats were detected with sufficient confidence. |
| `metadata` | object | Response metadata. |
| `metadata.requestUuid` | string | Unique Lakera request identifier. |
| `payload` | array<object> | Detected PII, profanity, or custom regex matches when requested. |

## Native endpoint

Through the native Lakera AI Guardrails API, this operation is `POST /guard` (base URL `https://api.lakera.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/screen-content-for-threats.md) for the provider-specific parameters and requirements.

