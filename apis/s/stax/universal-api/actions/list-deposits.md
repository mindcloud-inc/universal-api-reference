# Stax: List Deposits

Retrieves deposits from Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-deposits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-deposits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-deposits/run', {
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
| `endDate` | string | no | Deposit report end date |
| `startDate` | string | no | Deposit report start date |
| `timespan` | string | no | Named deposit report timespan |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "batchDate": "string",
      "createdAt": "string",
      "id": "string",
      "transactionCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Deposit amount. |
| `batchDate` | string | Deposit batch date. |
| `createdAt` | string | Creation timestamp. |
| `id` | string | Stax deposit identifier. |
| `transactionCount` | number | Number of transactions included in the deposit. |

## Native endpoint

Through the native Stax API, this operation is `GET /query/deposit` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deposits.md) for the provider-specific parameters and requirements.

