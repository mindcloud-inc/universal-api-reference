# Kontent.ai: Delete content type snippet

Deletes a content type snippet from Kontent.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-content-type-snippet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kontent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-content-type-snippet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "snippetIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/delete-content-type-snippet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "snippetIdentifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `snippetIdentifier` | string | yes | Kontent.ai content type snippet identifier to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the delete request completed successfully. |

## Native endpoint

Through the native Kontent.ai API, this operation is `DELETE https://manage.kontent.ai/v2/projects/:environment_id/snippets/:snippet_identifier` (base URL `https://deliver.kontent.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-content-type-snippet.md) for the provider-specific parameters and requirements.

