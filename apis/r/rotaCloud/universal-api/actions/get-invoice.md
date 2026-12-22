# RotaCloud: Get Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountDue": 1,
      "currencyCode": "string",
      "date": "string",
      "deleted": true,
      "downloadLink": "https://example.com",
      "downloadLinkExpiresAt": "https://example.com",
      "dueDate": "string",
      "id": "string",
      "status": "string",
      "total": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number |  |
| `currencyCode` | string |  |
| `date` | string |  |
| `deleted` | boolean |  |
| `downloadLink` | string |  |
| `downloadLinkExpiresAt` | string |  |
| `dueDate` | string |  |
| `id` | string |  |
| `status` | string |  |
| `total` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v2/invoices/:id` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

