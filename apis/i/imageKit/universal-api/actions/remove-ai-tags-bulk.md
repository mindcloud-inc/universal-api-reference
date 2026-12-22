# ImageKit.io: Remove AI Tags Bulk

Removes AI tags from multiple files in ImageKit.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/remove-ai-tags-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageKit.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/remove-ai-tags-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/remove-ai-tags-bulk/run', {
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
| `aiTags` | list<string> | no | Default: `["outdoor"]`. |
| `fileIds` | list<string> | no | Default: `["6995e3df5c7cd75eb84cddae"]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "successfullyUpdatedFileIds": [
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
| `successfullyUpdatedFileIds` | array<string> |  |

## Native endpoint

Through the native ImageKit.io API, this operation is `POST /files/removeAITags` (base URL `https://api.imagekit.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-ai-tags-bulk.md) for the provider-specific parameters and requirements.

