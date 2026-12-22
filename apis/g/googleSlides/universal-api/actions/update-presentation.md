# Google Slides: Update Presentation

Updates an existing presentation file in Google Slides.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/update-presentation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Slides `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/update-presentation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/update-presentation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | list<string> | yes | The ID of the presentation file to update. |
| `name` | string | yes | The new file name for the presentation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "kind": "string",
      "mimeType": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The file ID of the presentation. |
| `kind` | string | The Drive resource type. |
| `mimeType` | string | The file MIME type. |
| `name` | string | The updated file name. |

## Native endpoint

Through the native Google Slides API, this operation is `PATCH /drive/v3/files/:fileId` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-presentation.md) for the provider-specific parameters and requirements.

