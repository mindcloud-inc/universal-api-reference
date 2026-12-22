# Acumatica: List Bills



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-bills/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-bills/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-bills/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `ReferenceNbr,Type,Status,Vendor`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Details,Applications`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Status eq 'Open'`. |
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
      "Amount": {
        "value": 1
      },
      "ApprovedForPayment": {
        "value": true
      },
      "Balance": {
        "value": 1
      },
      "BranchID": {
        "value": "string"
      },
      "CashAccount": {
        "value": "string"
      },
      "CurrencyID": {
        "value": "string"
      },
      "Date": {
        "value": "string"
      },
      "Description": {
        "value": "string"
      },
      "DueDate": {
        "value": "string"
      },
      "Hold": {
        "value": true
      },
      "id": "string",
      "LastModifiedDateTime": {
        "value": "string"
      },
      "LocationID": {
        "value": "string"
      },
      "note": {
        "value": "string"
      },
      "PostPeriod": {
        "value": "string"
      },
      "Project": {
        "value": "string"
      },
      "ReferenceNbr": {
        "value": "string"
      },
      "rowNumber": 1,
      "Status": {
        "value": "string"
      },
      "TaxTotal": {
        "value": 1
      },
      "Terms": {
        "value": "string"
      },
      "Type": {
        "value": "string"
      },
      "Vendor": {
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
| `Amount.value` | number |  |
| `ApprovedForPayment.value` | boolean |  |
| `Balance.value` | number |  |
| `BranchID.value` | string |  |
| `CashAccount.value` | string |  |
| `CurrencyID.value` | string |  |
| `Date.value` | string |  |
| `Description.value` | string |  |
| `DueDate.value` | string |  |
| `Hold.value` | boolean |  |
| `id` | string |  |
| `LastModifiedDateTime.value` | string |  |
| `LocationID.value` | string |  |
| `note.value` | string |  |
| `PostPeriod.value` | string |  |
| `Project.value` | string |  |
| `ReferenceNbr.value` | string |  |
| `rowNumber` | number |  |
| `Status.value` | string |  |
| `TaxTotal.value` | number |  |
| `Terms.value` | string |  |
| `Type.value` | string |  |
| `Vendor.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Bill` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-bills.md) for the provider-specific parameters and requirements.

