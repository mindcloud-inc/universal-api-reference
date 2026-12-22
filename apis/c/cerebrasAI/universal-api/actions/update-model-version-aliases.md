# Cerebras AI: Update Model Version Aliases

Updates model version aliases in Cerebras AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/update-model-version-aliases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerebras AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/update-model-version-aliases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgName": "Ava Chen",
    "modelArchId": "string",
    "versionId": "string",
    "versionAliases[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/update-model-version-aliases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgName": "Ava Chen",
      "modelArchId": "string",
      "versionId": "string",
      "versionAliases[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgName` | string | yes |  |
| `modelArchId` | string | yes |  |
| `versionId` | string | yes |  |
| `versionAliases[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "versionAliases": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `versionAliases` | array<string> |  |

## Native endpoint

Through the native Cerebras AI API, this operation is `PATCH /management/v1/orgs/:orgName/models/:modelArchId/versions/:versionId` (base URL `https://api.cerebras.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-model-version-aliases.md) for the provider-specific parameters and requirements.

