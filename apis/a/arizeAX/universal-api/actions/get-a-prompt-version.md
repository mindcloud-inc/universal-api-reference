# Arize AX: Get a Prompt Version

Retrieves a prompt version from Arize AX.

```
POST https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/get-a-prompt-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Arize AX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/get-a-prompt-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "versionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arizeAX/actions/get-a-prompt-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "versionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `versionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commitHash": "string",
      "commitMessage": "string",
      "createdAt": "string",
      "createdByUserId": "string",
      "id": "string",
      "inputVariableFormat": "string",
      "invocationParams": {},
      "labels": [
        "string"
      ],
      "messages": [
        {}
      ],
      "model": "string",
      "promptId": "string",
      "provider": "string",
      "providerParams": {},
      "toolConfig": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commitHash` | string | Version commit hash |
| `commitMessage` | string | Version commit message |
| `createdAt` | string | Creation timestamp |
| `createdByUserId` | string | Creator user ID |
| `id` | string | Prompt version ID |
| `inputVariableFormat` | string | Prompt input variable format |
| `invocationParams` | object | Invocation parameters |
| `labels` | array<string> | Version labels |
| `messages` | array<object> | Prompt messages |
| `model` | string | Model name |
| `promptId` | string | Parent prompt ID |
| `provider` | string | Provider name |
| `providerParams` | object | Provider parameters |
| `toolConfig` | object | Tool configuration |

## Native endpoint

Through the native Arize AX API, this operation is `GET /v2/prompt-versions/:version_id` (base URL `https://api.arize.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-prompt-version.md) for the provider-specific parameters and requirements.

