# Salesforce: List Billing Credit Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/list-billing-credit-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesforce `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/list-billing-credit-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/list-billing-credit-notes/run', {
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
| `status` | list<string> | no | Match the current blng__Status__c value exactly. This does not detect a transition into that status. One of: `Cancelled`, `Draft`, `Posted`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "createdDate": "string",
      "lastModifiedDate": "string",
      "name": "Ava Chen",
      "blngStatusC": "string",
      "blngRelatedInvoiceC": "string",
      "blngSubtotalC": 1,
      "blngTaxAmountC": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Provisional documentation-based field; runtime confirmation pending. |
| `createdDate` | string | Provisional documentation-based field; runtime confirmation pending. |
| `lastModifiedDate` | string | Provisional documentation-based field; runtime confirmation pending. |
| `name` | string | Provisional documentation-based field; runtime confirmation pending. |
| `blngStatusC` | string | Provisional documentation-based field; runtime confirmation pending. |
| `blngRelatedInvoiceC` | string | Provisional documentation-based field; runtime confirmation pending. |
| `blngSubtotalC` | number | Provisional documentation-based field; runtime confirmation pending. |
| `blngTaxAmountC` | number | Provisional documentation-based field; runtime confirmation pending. |

## Native endpoint

Through the native Salesforce API, this operation is `GET /services/data/v61.0/query` (base URL `https://{{credentials.companyDomainName}}.my.salesforce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-billing-credit-notes.md) for the provider-specific parameters and requirements.

