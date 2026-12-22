# Spondyr: Update Transaction Type

Updates an existing transaction type in Spondyr.

```
POST https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/update-transaction-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spondyr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/update-transaction-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionType": "string",
    "name": "Ava Chen",
    "templateJson": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/update-transaction-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionType": "string",
      "name": "Ava Chen",
      "templateJson": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionType` | string | yes | The existing transaction type name to update. |
| `name` | string | yes | The new transaction type name. |
| `templateJson` | string | yes | Sample JSON payload that defines the transaction type schema. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "APIStatus": "string",
      "ErrorMessage": "string",
      "ReferenceID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `APIStatus` | string |  |
| `ErrorMessage` | string |  |
| `ReferenceID` | string | Updated transaction type identifier. |

## Native endpoint

Through the native Spondyr API, this operation is `PUT /TransactionType` (base URL `https://client.spondyr.io/api/v1.0.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-transaction-type.md) for the provider-specific parameters and requirements.

