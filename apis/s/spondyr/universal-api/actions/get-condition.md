# Spondyr: Get Condition

Retrieves a condition for a transaction type in Spondyr.

```
POST https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/get-condition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spondyr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/get-condition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "condition": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/get-condition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "condition": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionType` | string | no | Optional transaction type context. |
| `condition` | string | yes | The condition name to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "APIStatus": "string",
      "ErrorMessage": "string",
      "FieldName": "Ava Chen",
      "Name": "Ava Chen",
      "PossibleValues": "string",
      "TransactionType": "string"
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
| `FieldName` | string |  |
| `Name` | string |  |
| `PossibleValues` | string |  |
| `TransactionType` | string |  |

## Native endpoint

Through the native Spondyr API, this operation is `GET /Condition` (base URL `https://client.spondyr.io/api/v1.0.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-condition.md) for the provider-specific parameters and requirements.

