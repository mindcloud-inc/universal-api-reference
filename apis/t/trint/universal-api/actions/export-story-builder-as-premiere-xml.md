# Trint: Export Story Builder as Premiere XML

Exports a Story Builder file as Premiere XML from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-story-builder-as-premiere-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-story-builder-as-premiere-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-story-builder-as-premiere-xml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The story builder file identifier to export. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `title` | string | Exported asset title. |
| `url` | string | Temporary download URL for the exported asset. |

## Native endpoint

Through the native Trint API, this operation is `GET /export/story-builder/project_xml/:fileId` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-story-builder-as-premiere-xml.md) for the provider-specific parameters and requirements.

