# Google Slides: Insert Text

Inserts text into a shape, text box, placeholder, or table cell on a slide.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/insert-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Slides `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/insert-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "presentationId": "string",
    "objectId": "i0",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/insert-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "presentationId": "string",
      "objectId": "i0",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presentationId` | list<string> | yes | The ID of the presentation to update. |
| `objectId` | string | yes | Object ID of the shape or table to insert text into. Example: `i0`. |
| `text` | string | yes | Text to insert. A newline starts a new paragraph. |
| `insertionIndex` | number | no | Zero-based index, in Unicode code units, where the text is inserted. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cellLocation` | object | no | Only for table cells; Object ID must then be a table. |
| `cellLocation.rowIndex` | number | no | Zero-based row index. |
| `cellLocation.columnIndex` | number | no | Zero-based column index. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "presentationId": "string",
      "writeControl": {
        "requiredRevisionId": "string"
      },
      "commentUpdateState": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `presentationId` | string | The ID of the presentation that was updated. |
| `writeControl.requiredRevisionId` | string | Revision ID of the presentation after the update, usable for conditional writes. |
| `commentUpdateState` | string | Whether the request changed comments. |

## Native endpoint

Through the native Google Slides API, this operation is `POST /v1/presentations/[:presentationId]\:batchUpdate` (base URL `https://slides.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insert-text.md) for the provider-specific parameters and requirements.

