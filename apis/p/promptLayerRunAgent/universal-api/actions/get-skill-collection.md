# PromptLayer Run Agent: Get Skill Collection

Retrieves a PromptLayer skill collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-skill-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PromptLayer Run Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-skill-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-skill-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Skill collection UUID, name, or root path. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | list | no | Optional response format. Use zip for an archive download. |
| `label` | string | no | Release label for the version to fetch. |
| `version` | number | no | Specific version number to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "files": {},
      "skillCollection": {},
      "success": true,
      "version": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `files` | object |  |
| `skillCollection` | object |  |
| `success` | boolean |  |
| `version` | object |  |

## Native endpoint

Through the native PromptLayer Run Agent API, this operation is `GET /api/public/v2/skill-collections/:identifier` (base URL `https://api.promptlayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-skill-collection.md) for the provider-specific parameters and requirements.

