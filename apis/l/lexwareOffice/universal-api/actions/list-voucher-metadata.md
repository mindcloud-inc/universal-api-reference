# Lexware Office: List Voucher Metadata

Retrieves and filters voucher metadata in Lexware Office.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/list-voucher-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lexware Office `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/list-voucher-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voucherType": "any",
    "voucherStatus": "any"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/list-voucher-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voucherType": "any",
      "voucherStatus": "any"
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
| `voucherType` | string | yes | Comma-separated voucher types or any. Default: `any`. Example: `any`. |
| `voucherStatus` | string | yes | Comma-separated voucher statuses or any. Default: `any`. Example: `any`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `archived` | boolean | no | Filter archived vouchers. Example: `false`. |
| `contactId` | string | no | Existing Lexware contact ID. Example: `4e8a4c65-bd7e-4b4b-b4ed-1c8d6d6a6abc`. |
| `voucherDateFrom` | date | no | Filter by voucher date from yyyy-MM-dd. Example: `2026-03-01`. |
| `voucherDateTo` | date | no | Filter by voucher date to yyyy-MM-dd. Example: `2026-03-31`. |
| `createdDateFrom` | date | no | Filter by created date from yyyy-MM-dd. Example: `2026-03-01`. |
| `createdDateTo` | date | no | Filter by created date to yyyy-MM-dd. Example: `2026-03-31`. |
| `updatedDateFrom` | date | no | Filter by updated date from yyyy-MM-dd. Example: `2026-03-01`. |
| `updatedDateTo` | date | no | Filter by updated date to yyyy-MM-dd. Example: `2026-03-31`. |
| `voucherNumber` | string | no | Exact voucher number filter. Example: `RE-2026-0001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "contactName": "Ava Chen",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "openAmount": 1,
      "totalAmount": 1,
      "updatedDate": "2026-05-07T12:00:00.000Z",
      "voucherDate": "2026-05-07T12:00:00.000Z",
      "voucherNumber": "string",
      "voucherStatus": "string",
      "voucherType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `contactName` | string |  |
| `createdDate` | date |  |
| `currency` | string |  |
| `dueDate` | date |  |
| `id` | string |  |
| `openAmount` | number |  |
| `totalAmount` | number |  |
| `updatedDate` | date |  |
| `voucherDate` | date |  |
| `voucherNumber` | string |  |
| `voucherStatus` | string |  |
| `voucherType` | string |  |

## Native endpoint

Through the native Lexware Office API, this operation is `GET /v1/voucherlist` (base URL `https://api.lexware.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-voucher-metadata.md) for the provider-specific parameters and requirements.

