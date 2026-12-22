# Storydoc: Get Story Details

Retrieves story details from Storydoc.

```
POST https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-story-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storydoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-story-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-story-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyId` | string | yes | The ID of the story to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dynamicVariables": {},
      "id": "string",
      "previewUrl": "https://example.com",
      "status": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Timestamp when the story was created. |
| `dynamicVariables` | object | Dynamic variable configuration for the story. Current runtime evidence returned an empty collection for this field. |
| `id` | string | Unique identifier for the story. |
| `previewUrl` | string | Preview URL for the story when available. |
| `status` | string | Current Storydoc status for the story. |
| `title` | string | Title of the story. |

## Native endpoint

Through the native Storydoc API, this operation is `GET /v2/stories/:storyId` (base URL `https://api.storydoc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story-details.md) for the provider-specific parameters and requirements.

