# finaX: Merge PDF And XML

Creates a ZUGFeRD PDF by merging PDF and XML in finaX.

```
POST https://connect.mindcloud.co/v2/universal/apps/finaX/actions/merge-pdf-and-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a finaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finaX/actions/merge-pdf-and-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFile": "string",
    "xmlFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finaX/actions/merge-pdf-and-xml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfFile": "string",
      "xmlFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdfFile` | file | yes | PDF file to merge. |
| `xmlFile` | file | yes | XML file to merge. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native finaX API returns.

## Native endpoint

Through the native finaX API, this operation is `POST /v1/pdf/merge/` (base URL `https://api.finax.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-pdf-and-xml.md) for the provider-specific parameters and requirements.

