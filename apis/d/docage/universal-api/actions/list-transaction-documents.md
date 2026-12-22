# Docage: List Transaction Documents

Downloads all documents from a Docage transaction.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-documents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/list-transaction-documents/run', {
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
| `id` | string | yes | The Docage transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CultureInfo": "string",
      "FileName": "Ava Chen",
      "FriendlyName": "Ava Chen",
      "IsSignedVersion": true,
      "KeepFileNameDuringReplacement": true,
      "Name": "Ava Chen",
      "NbPages": 1,
      "Order": 1,
      "TemplateFileId": "string",
      "TransactionDocumentId": "string",
      "TransactionId": "string",
      "Type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CultureInfo` | string |  |
| `FileName` | string |  |
| `FriendlyName` | string |  |
| `IsSignedVersion` | boolean |  |
| `KeepFileNameDuringReplacement` | boolean |  |
| `Name` | string |  |
| `NbPages` | number |  |
| `Order` | number |  |
| `TemplateFileId` | string |  |
| `TransactionDocumentId` | string |  |
| `TransactionId` | string |  |
| `Type` | number |  |

## Native endpoint

Through the native Docage API, this operation is `GET /Transactions/GetTransactionFiles/:id` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transaction-documents.md) for the provider-specific parameters and requirements.

