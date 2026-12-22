# Hume: Create tool



```
POST https://connect.mindcloud.co/v2/universal/apps/hume/actions/create-tool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/create-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "parameters": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hume/actions/create-tool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "parameters": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Tool name. |
| `parameters` | string | yes | Stringified JSON Schema defining tool parameters. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Optional tool description. |
| `fallbackContent` | string | no | Optional fallback response content. |
| `versionDescription` | string | no | Optional tool version description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": 1,
      "description": "string",
      "fallbackContent": "string",
      "id": "string",
      "modifiedOn": 1,
      "name": "Ava Chen",
      "parameters": "string",
      "toolType": "string",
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
| `createdOn` | number |  |
| `description` | string |  |
| `fallbackContent` | string |  |
| `id` | string |  |
| `modifiedOn` | number |  |
| `name` | string |  |
| `parameters` | string |  |
| `toolType` | string |  |
| `version` | number |  |
| `versionDescription` | string |  |
| `versionType` | string |  |

## Native endpoint

Through the native Hume API, this operation is `POST /v0/evi/tools` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-tool.md) for the provider-specific parameters and requirements.

