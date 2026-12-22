# Invoice Ninja: Client Statement PDF



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/client-statement-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/client-statement-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-01-01",
    "endDate": "2026-03-20",
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/client-statement-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-01-01",
      "endDate": "2026-03-20",
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date for the statement period in Y-m-d format. Example: `2026-01-01`. |
| `endDate` | string | yes | End date for the statement period in Y-m-d format. Example: `2026-03-20`. |
| `clientId` | string | yes | Hashed client ID for the statement. |
| `showPaymentsTable` | boolean | no | Whether to include the payments table in the PDF. |
| `showCreditsTable` | boolean | no | Whether to include the credits table in the PDF. |
| `showAgingTable` | boolean | no | Whether to include the aging table in the PDF. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Raw PDF payload returned by Invoice Ninja for the generated client statement. |

## Native endpoint

Through the native Invoice Ninja API, this operation is `POST /client_statement` (base URL `https://invoicing.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/client-statement-pdf.md) for the provider-specific parameters and requirements.

