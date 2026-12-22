# Airiam AI: List Models

Retrieves a list of models from Airiam AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airiam AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeSystem` | boolean | no | Whether to include system models. |
| `modelRating` | number | no | Filter models by rating. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "baseModel": "string",
      "chatCredits": 1,
      "contextWindow": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "hasVision": true,
      "icon": "string",
      "id": "string",
      "imageGen": true,
      "instructionFollowing": true,
      "internalUseOnly": true,
      "maxCompletionTokens": 1,
      "modelRating": 1,
      "name": "Ava Chen",
      "pdfVision": true,
      "promptWrapper": {},
      "settingsAvailable": [
        {}
      ],
      "updated": "2026-05-07T12:00:00.000Z",
      "usesSystemPrompts": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the model is active. |
| `baseModel` | string | Provider base model identifier used by detail endpoints. |
| `chatCredits` | number | Chat credit cost. |
| `contextWindow` | number | Model context window size. |
| `created` | date | Model creation timestamp. |
| `description` | string | Model description. |
| `hasVision` | boolean | Whether the model supports vision input. |
| `icon` | string | Model provider icon key. |
| `id` | string | Model UUID. |
| `imageGen` | boolean | Whether the model generates images. |
| `instructionFollowing` | boolean | Whether instruction following is enabled. |
| `internalUseOnly` | boolean | Whether the model is internal only. |
| `maxCompletionTokens` | number | Maximum completion tokens when provided. |
| `modelRating` | number | Airiam model rating. |
| `name` | string | Model display name. |
| `pdfVision` | boolean | Whether the model supports PDF vision. |
| `promptWrapper` | object | Prompt wrapper metadata. |
| `settingsAvailable` | array<object> | Configurable model settings. |
| `updated` | date | Model update timestamp. |
| `usesSystemPrompts` | boolean | Whether the model supports system prompts. |

## Native endpoint

Through the native Airiam AI API, this operation is `GET /api/v1/models` (base URL `https://platform.sectorflow.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

