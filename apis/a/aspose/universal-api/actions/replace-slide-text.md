# Aspose: Replace Slide Text

Replaces text within a slide in Aspose.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspose/actions/replace-slide-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspose `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspose/actions/replace-slide-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "slideIndex": 1,
    "oldValue": "string",
    "newValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspose/actions/replace-slide-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "slideIndex": 1,
      "oldValue": "string",
      "newValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | The presentation file name. |
| `slideIndex` | number | yes | The 1-based slide index. |
| `oldValue` | string | yes | The text value to replace. |
| `newValue` | string | yes | The replacement text value. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Aspose API returns.

## Native endpoint

Through the native Aspose API, this operation is `POST /slides/:name/slides/:slideIndex/replaceText` (base URL `https://api.aspose.cloud/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-slide-text.md) for the provider-specific parameters and requirements.

