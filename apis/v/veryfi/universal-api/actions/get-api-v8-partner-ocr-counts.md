# Veryfi: Get ocr-counts

Retrieves OCR counts from Veryfi.

```
POST https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-ocr-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veryfi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-ocr-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-ocr-counts/run', {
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
| `ocrType` | string<string> | no | Possible values: [ pepsico_codes , pepsico_caps ] Default value: pepsico_codes OCR type |
| `createdDateGt` | string | no | Created date filter greater than. |
| `createdDateLt` | string | no | Created date filter lower than. |
| `createdDateGte` | string | no | Created date filter greater or equal. |
| `createdDateLte` | string | no | Created date filter lower or equal. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "number_of_scans": 1,
      "source": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `number_of_scans` | number |  |
| `source` | string |  |

## Native endpoint

Through the native Veryfi API, this operation is `GET /api/v8/partner/ocr-counts` (base URL `https://api.veryfi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-v8-partner-ocr-counts.md) for the provider-specific parameters and requirements.

