# Housecall Pro: Preview Invoice by UUID



```
POST https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/preview-invoice-by-uuid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Housecall Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/preview-invoice-by-uuid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "invoice_b0068ccfac5e47309ddfe99d5a51f578"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/preview-invoice-by-uuid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "invoice_b0068ccfac5e47309ddfe99d5a51f578"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | The UUID of the invoice to preview. Example: `invoice_b0068ccfac5e47309ddfe99d5a51f578`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Binary HTML preview bytes. |
| `type` | string | Buffer marker for the HTML preview payload. |

## Native endpoint

Through the native Housecall Pro API, this operation is `GET /api/invoices/:uuid/preview` (base URL `https://api.housecallpro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-invoice-by-uuid.md) for the provider-specific parameters and requirements.

