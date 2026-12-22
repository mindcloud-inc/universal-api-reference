# Tarvent: Get Account Invoice

Retrieves an account invoice from Tarvent by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/get-account-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tarvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/get-account-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/get-account-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | The Tarvent invoice ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountPaid": 1,
      "billPeriodEndUtc": "2026-05-07T12:00:00.000Z",
      "billPeriodStartUtc": "2026-05-07T12:00:00.000Z",
      "dueUtc": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "pdfDownloadUrl": "https://example.com",
      "status": "string",
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountPaid` | number |  |
| `billPeriodEndUtc` | date |  |
| `billPeriodStartUtc` | date |  |
| `dueUtc` | date |  |
| `id` | string |  |
| `pdfDownloadUrl` | string |  |
| `status` | string |  |
| `totalAmount` | number |  |

## Native endpoint

Through the native Tarvent API, this operation is `POST /graphql` (base URL `https://api.tarvent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-invoice.md) for the provider-specific parameters and requirements.

