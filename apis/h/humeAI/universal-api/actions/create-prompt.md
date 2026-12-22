# Hume AI: Create Prompt

Creates a new EVI prompt in Hume AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/create-prompt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/create-prompt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/create-prompt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Prompt name. |
| `text` | string | yes | Prompt text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": 1,
      "id": "string",
      "modifiedOn": 1,
      "name": "Ava Chen",
      "promptExpansion": {},
      "text": "string",
      "version": 1,
      "versionDescription": "string",
      "versionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | number | Creation timestamp in milliseconds. |
| `id` | string | Prompt ID. |
| `modifiedOn` | number | Last modification timestamp in milliseconds. |
| `name` | string | Prompt name. |
| `promptExpansion` | object | Prompt expansion settings. |
| `text` | string | Prompt text. |
| `version` | number | Prompt version number. |
| `versionDescription` | string | Optional version description. |
| `versionType` | string | Prompt version type. |

## Native endpoint

Through the native Hume AI API, this operation is `POST /v0/evi/prompts` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-prompt.md) for the provider-specific parameters and requirements.

