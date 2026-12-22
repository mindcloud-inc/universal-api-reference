# Bump.sh: Update Preview

Updates an existing preview in Bump.sh.

```
POST https://connect.mindcloud.co/v2/universal/apps/bumpsh/actions/update-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bump.sh `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bumpsh/actions/update-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "definition": "string",
    "preview_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bumpsh/actions/update-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "definition": "string",
      "preview_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `definition` | string | yes | Serialized OpenAPI or AsyncAPI definition used to update the preview. |
| `preview_id` | string | yes | Preview ID returned by Create Preview. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bump.sh API returns.

## Native endpoint

Through the native Bump.sh API, this operation is `PUT previews/:preview_id` (base URL `https://bump.sh/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-preview.md) for the provider-specific parameters and requirements.

