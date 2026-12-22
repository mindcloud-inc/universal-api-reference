# Acumatica: Get Payment



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-payment-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-payment-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "671e3b2c-d87f-e411-beca-00b56d0561c2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-payment-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "671e3b2c-d87f-e411-beca-00b56d0561c2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Acumatica entity ID (GUID) returned in the record's id field. Example: `671e3b2c-d87f-e411-beca-00b56d0561c2`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `ReferenceNbr,Type,Status,Customer`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `ApplicationHistory`. |
| `custom` | string | no | Comma-separated custom fields to return. Example: `ReferenceNbr,Status`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "ApplicationDate": {
        "value": "string"
      },
      "AppliedToDocuments": {
        "value": 1
      },
      "Branch": {
        "value": "string"
      },
      "CurrencyID": {
        "value": "string"
      },
      "CustomerID": {
        "value": "string"
      },
      "Description": {
        "value": "string"
      },
      "Hold": {
        "value": true
      },
      "id": "string",
      "LastModifiedDateTime": {
        "value": "string"
      },
      "note": {
        "value": "string"
      },
      "PaymentAmount": {
        "value": 1
      },
      "ReferenceNbr": {
        "value": "string"
      },
      "rowNumber": 1,
      "SaveCard": {
        "value": true
      },
      "Status": {
        "value": "string"
      },
      "Type": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.files:put` | string |  |
| `_links.self` | string |  |
| `ApplicationDate.value` | string |  |
| `AppliedToDocuments.value` | number |  |
| `Branch.value` | string |  |
| `CurrencyID.value` | string |  |
| `CustomerID.value` | string |  |
| `Description.value` | string |  |
| `Hold.value` | boolean |  |
| `id` | string |  |
| `LastModifiedDateTime.value` | string |  |
| `note.value` | string |  |
| `PaymentAmount.value` | number |  |
| `ReferenceNbr.value` | string |  |
| `rowNumber` | number |  |
| `SaveCard.value` | boolean |  |
| `Status.value` | string |  |
| `Type.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Payment/:id` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-by-id.md) for the provider-specific parameters and requirements.

