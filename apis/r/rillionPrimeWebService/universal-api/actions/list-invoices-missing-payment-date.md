# Rillion Prime Web Service: List Invoices Missing Payment Date

List invoices that have no payment date registered in Prime.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-missing-payment-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-missing-payment-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromAccountCodingDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-missing-payment-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromAccountCodingDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | list<string> | no | Company ID to scope the call. |
| `fromAccountCodingDate` | string | yes | Only include invoices with accounting date on or after this date (yyyy-MM-dd). The server rejects the call without it (verified live). |
| `erpFilter` | string | no | ERP identifier to filter by. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rillion Prime Web Service API returns.

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invoices-missing-payment-date.md) for the provider-specific parameters and requirements.

