# Zoho Books: List Estimates



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/list-estimates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Books `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/list-estimates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/list-estimates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string"
    },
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
| `organizationId` | list | yes |  |
| `estimateNumber` | string | no | Example: `EST-00002`. |
| `referenceNumber` | string | no | Example: `QRT-12346`. |
| `customerName` | string | no | Example: `Mr. Gabriel Rodrigues`. |
| `total` | number | no | Example: `40.6`. |
| `customerId` | list | no |  |
| `itemId` | list | no |  |
| `itemName` | string | no | Example: `Codex Stage3 Item 20260311 Updated`. |
| `itemDescription` | string | no | Example: `Updated during Zoho Books Stage 3 validation`. |
| `expiryDate` | string | no | Example: `2026-03-31`. |
| `date` | date | no | Example: `2026-03-11`. |
| `status` | list | no | One of: `0`, `1`, `2`, `3`, `4`, `5`. |
| `filterBy` | list | no | One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`. |
| `searchText` | string | no | Example: `EST-00002`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customField` | string | no | Example: `ApprovalStatus`. |
| `zcrmPotentialId` | number | no | Example: `460000000026049`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedDate": "string",
      "clientViewedTime": "string",
      "createdTime": "string",
      "currencyCode": "string",
      "currencyId": "string",
      "customerId": "string",
      "customerName": "Ava Chen",
      "date": "2026-05-07T12:00:00.000Z",
      "declinedDate": "string",
      "estimateId": "string",
      "estimateNumber": "string",
      "expiryDate": "string",
      "hasAttachment": true,
      "isViewedByClient": true,
      "lastModifiedTime": "string",
      "referenceNumber": "string",
      "salespersonId": "string",
      "salespersonName": "Ava Chen",
      "status": "string",
      "tags": [
        {}
      ],
      "templateId": "string",
      "templateType": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedDate` | string | Accepted date when present. |
| `clientViewedTime` | string | Client viewed timestamp when present. |
| `createdTime` | string | Creation timestamp. |
| `currencyCode` | string | Currency code. |
| `currencyId` | string | Currency identifier. |
| `customerId` | string | Customer identifier. |
| `customerName` | string | Customer name. |
| `date` | date | Estimate date. |
| `declinedDate` | string | Declined date when present. |
| `estimateId` | string | Unique identifier of the estimate. |
| `estimateNumber` | string | Estimate number. |
| `expiryDate` | string | Expiry date when present. |
| `hasAttachment` | boolean | Whether the estimate has an attachment. |
| `isViewedByClient` | boolean | Whether the estimate was viewed by the client. |
| `lastModifiedTime` | string | Last modification timestamp. |
| `referenceNumber` | string | External reference number. |
| `salespersonId` | string | Salesperson identifier when present. |
| `salespersonName` | string | Salesperson name when present. |
| `status` | string | Estimate status. |
| `tags` | array<object> | Tags associated with the estimate. |
| `templateId` | string | Template identifier. |
| `templateType` | string | Template type. |
| `total` | number | Estimate total amount. |

## Native endpoint

Through the native Zoho Books API, this operation is `GET /estimates` (base URL `https://www.zohoapis.com/books/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-estimates.md) for the provider-specific parameters and requirements.

