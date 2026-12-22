# Spondyr: Create Condition

Creates a new condition for a transaction type in Spondyr.

```
POST https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/create-condition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spondyr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/create-condition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionType": "string",
    "name": "Ava Chen",
    "fieldName": "Ava Chen",
    "possibleValues": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/create-condition/run', {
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
      "fieldName": "Ava Chen",
      "possibleValues": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionType` | string | yes | The transaction type the condition belongs to. |
| `name` | string | yes | The new condition name. |
| `fieldName` | string | yes | The field name the condition evaluates. |
| `possibleValues` | string | yes | The newline-delimited possible values for the condition. |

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
| `ReferenceID` | string | Created condition identifier. |

## Native endpoint

Through the native Spondyr API, this operation is `POST /Condition` (base URL `https://client.spondyr.io/api/v1.0.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-condition.md) for the provider-specific parameters and requirements.

