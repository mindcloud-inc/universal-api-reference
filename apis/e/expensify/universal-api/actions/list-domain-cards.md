# Expensify: List Domain Cards

Retrieves domain cards from Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-domain-cards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-domain-cards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-domain-cards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain to list assigned cards for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bank": "string",
      "cardId": "string",
      "cardName": "Ava Chen",
      "cardNumber": "string",
      "created": "string",
      "email": "ava@example.com",
      "externalEmployeeID": "string",
      "lastImport": "string",
      "lastImportResult": 1,
      "reimbursable": true,
      "scrapeMinDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bank` | string |  |
| `cardId` | string |  |
| `cardName` | string |  |
| `cardNumber` | string |  |
| `created` | string |  |
| `email` | string |  |
| `externalEmployeeID` | string |  |
| `lastImport` | string |  |
| `lastImportResult` | number |  |
| `reimbursable` | boolean |  |
| `scrapeMinDate` | string |  |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-domain-cards.md) for the provider-specific parameters and requirements.

