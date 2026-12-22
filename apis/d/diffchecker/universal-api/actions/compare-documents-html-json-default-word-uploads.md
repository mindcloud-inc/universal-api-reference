# Diffchecker: Compare Documents (HTML JSON, Default Word, Uploads)

Compares documents in Diffchecker and returns a word-level HTML JSON diff from uploads.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-documents-html-json-default-word-uploads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffchecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-documents-html-json-default-word-uploads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "left_pdf": "string",
    "right_pdf": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-documents-html-json-default-word-uploads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "left_pdf": "string",
      "right_pdf": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `left_pdf` | file | yes | Left PDF upload. |
| `right_pdf` | file | yes | Right PDF upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "css": "string",
      "html": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `css` | string | CSS styles for the rendered PDF diff. |
| `html` | string | Rendered PDF diff HTML markup. |

## Native endpoint

Through the native Diffchecker API, this operation is `POST /pdf` (base URL `https://api.diffchecker.com/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-documents-html-json-default-word-uploads.md) for the provider-specific parameters and requirements.

