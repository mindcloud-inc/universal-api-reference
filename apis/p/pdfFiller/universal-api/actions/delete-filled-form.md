# PdfFiller: Delete Filled Form

Deletes an existing filled form from PdfFiller.

```
POST https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/delete-filled-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PdfFiller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/delete-filled-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkToFillId": "https://example.com",
    "filledFormId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/delete-filled-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkToFillId": "https://example.com",
      "filledFormId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkToFillId` | string | yes |  |
| `filledFormId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `total` | number |  |

## Native endpoint

Through the native PdfFiller API, this operation is `DELETE /v2/fillable_forms/:linkToFillId/filled_forms/:filledFormId` (base URL `https://api.pdffiller.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-filled-form.md) for the provider-specific parameters and requirements.

