# WiseOCR: Extract Receipt Data From Text

Retrieves extracted receipt data from WiseOCR using text.

```
POST https://connect.mindcloud.co/v2/universal/apps/wiseOCR/actions/extract-receipt-data-from-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WiseOCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiseOCR/actions/extract-receipt-data-from-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiseOCR/actions/extract-receipt-data-from-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `text` | string | yes | Text content of the receipt or invoice. |
| `skipItems` | boolean | no | Skip detailed line item extraction to speed up processing. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WiseOCR API returns.

## Native endpoint

Through the native WiseOCR API, this operation is `POST /text` (base URL `https://api.wiseocr.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-receipt-data-from-text.md) for the provider-specific parameters and requirements.

