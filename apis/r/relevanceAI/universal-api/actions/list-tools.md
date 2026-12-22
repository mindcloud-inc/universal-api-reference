# Relevance AI: List Tools



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-tools/run', {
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
| `pageSize` | number | no | Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "is_hidden": true,
      "project": "string",
      "public": true,
      "studio_id": "string",
      "title": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | The tool description. |
| `is_hidden` | boolean | Whether the tool is hidden. |
| `project` | string | The Relevance AI project ID. |
| `public` | boolean | Whether the tool is public. |
| `studio_id` | string | The tool ID. |
| `title` | string | The tool title. |
| `version` | string | The tool version. |

## Native endpoint

Through the native Relevance AI API, this operation is `GET /studios/list` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tools.md) for the provider-specific parameters and requirements.

