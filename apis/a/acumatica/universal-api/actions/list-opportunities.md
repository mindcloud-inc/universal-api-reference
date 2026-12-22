# Acumatica: List Opportunities



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-opportunities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-opportunities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-opportunities/run', {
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
| `select` | string | no | Comma-separated fields. WeightTotal can be empty on a list even when the record has a weighted amount. If empty, use Get Opportunity with the row's id and select WeightTotal. Do not treat a blank value as zero. Example: `OpportunityID,Amount,Stage,WeightTotal`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Contact,Products`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Status eq 'Open'`. |
| `custom` | string | no | Comma-separated custom fields to return. Example: `OpportunityID,Subject`. |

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
      "Branch": {
        "value": "string"
      },
      "BusinessAccount": {
        "value": "string"
      },
      "ClassID": {
        "value": "string"
      },
      "CurrencyID": {
        "value": "string"
      },
      "CurrencyViewState": {
        "value": true
      },
      "Details": {
        "value": "string"
      },
      "Discount": {
        "value": 1
      },
      "Estimation": {
        "value": "string"
      },
      "id": "string",
      "LastModifiedDateTime": {
        "value": "string"
      },
      "Location": {
        "value": "string"
      },
      "ManualAmount": {
        "value": true
      },
      "note": {
        "value": "string"
      },
      "NoteID": {
        "value": "string"
      },
      "OpportunityID": {
        "value": "string"
      },
      "Owner": {
        "value": "string"
      },
      "OwnerEmployeeName": {
        "value": "Ava Chen"
      },
      "Project": {
        "value": "string"
      },
      "Reason": {
        "value": "string"
      },
      "rowNumber": 1,
      "Source": {
        "value": "string"
      },
      "SourceCampaign": {
        "value": "string"
      },
      "Stage": {
        "value": "string"
      },
      "Status": {
        "value": "string"
      },
      "Subject": {
        "value": "string"
      },
      "Total": {
        "value": 1
      },
      "weightTotal": {
        "value": 1
      },
      "WorkgroupDescription": {
        "value": "string"
      },
      "WorkgroupID": {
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
| `Branch.value` | string |  |
| `BusinessAccount.value` | string |  |
| `ClassID.value` | string |  |
| `CurrencyID.value` | string |  |
| `CurrencyViewState.value` | boolean |  |
| `Details.value` | string |  |
| `Discount.value` | number |  |
| `Estimation.value` | string |  |
| `id` | string |  |
| `LastModifiedDateTime.value` | string |  |
| `Location.value` | string |  |
| `ManualAmount.value` | boolean |  |
| `note.value` | string |  |
| `NoteID.value` | string |  |
| `OpportunityID.value` | string |  |
| `Owner.value` | string |  |
| `OwnerEmployeeName.value` | string |  |
| `Project.value` | string |  |
| `Reason.value` | string |  |
| `rowNumber` | number |  |
| `Source.value` | string |  |
| `SourceCampaign.value` | string |  |
| `Stage.value` | string |  |
| `Status.value` | string |  |
| `Subject.value` | string |  |
| `Total.value` | number |  |
| `weightTotal.value` | number | Weighted amount, when returned. If empty, request WeightTotal with Get Opportunity using this record's id. |
| `WorkgroupDescription.value` | string |  |
| `WorkgroupID.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Opportunity` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-opportunities.md) for the provider-specific parameters and requirements.

