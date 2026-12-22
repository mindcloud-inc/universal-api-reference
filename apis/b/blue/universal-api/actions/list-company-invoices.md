# Blue: List Company Invoices

Retrieves invoices for a Blue company.

```
POST https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-company-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-company-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-company-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | Blue company node ID. |
| `limit` | number | no | Maximum number of invoices to return. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "currency": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "hostedUrl": "https://example.com",
      "id": "string",
      "pdfUrl": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `currency` | string |  |
| `date` | date |  |
| `hostedUrl` | string |  |
| `id` | string |  |
| `pdfUrl` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Blue API, this operation is `POST /graphql` (base URL `https://api.blue.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-invoices.md) for the provider-specific parameters and requirements.

