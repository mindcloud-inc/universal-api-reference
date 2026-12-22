# Port API AI: Update Auto Discovery Suggestion



```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/update-auto-discovery-suggestion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/update-auto-discovery-suggestion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityIdentifier": "string",
    "invocationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/update-auto-discovery-suggestion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityIdentifier": "string",
      "invocationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `blueprint` | string | no | Suggested blueprint identifier. |
| `entityIdentifier` | string | yes | The entity identifier. |
| `identifier` | string | no | Suggested entity identifier. |
| `invocationId` | string | yes | The auto-discovery invocation identifier. |
| `title` | string | no | Suggested entity title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Port API AI API, this operation is `PATCH /ai/entities-auto-discovery/:invocation_id/suggestions/:entity_identifier` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-auto-discovery-suggestion.md) for the provider-specific parameters and requirements.

