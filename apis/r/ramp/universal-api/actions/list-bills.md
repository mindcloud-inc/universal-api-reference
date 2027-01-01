# Ramp: List Bills



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-bills/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-bills/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-bills/run', {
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
| `entityId` | string | no | Filter bills by entity. Use a UUID. |
| `customerFriendlyPaymentId` | string | no | Filter bills by exact customer-friendly payment ID. Returns all bills belonging to the same payment or batch payment. |
| `draftBillId` | string | no | Filter bills by exact draft bill ID. Use a UUID. |
| `invoiceNumber` | string | no | Filter bills by exact invoice number. |
| `remoteId` | string | no | Filter bills by exact remote ID. |
| `accountingFieldSelectionId` | string | no | Filter bills by its accounting field selection. Bills that are coded with this accounting field will be returned. Use a UUID. |
| `statusSummaries` | list | no | Filter by bill status. In Universal API requests, send one status or a comma-separated string of statuses. One of: `APPROVAL_PENDING`, `APPROVAL_REJECTED`, `ARCHIVED`, `AWAITING_PAYMENT`, `AWAITING_RELEASE`, `BLOCKED`, `HELD_BY_PROVIDER`, `ON_HOLD`, `PAYMENT_COMPLETED`, `PAYMENT_DETAILS_MISSING`, `PAYMENT_ERROR`, `PAYMENT_NOT_INSTRUCTED`, `PAYMENT_PROCESSING`, `PAYMENT_READY`, `PAYMENT_SCHEDULED`, `PENDING_VENDOR_APPROVAL`, `TRANSACTION_PENDING`, `WAITING_FOR_TRANSACTION_MATCH`, `WAITING_FOR_TRANSFER_MATCH`, `WAITING_FOR_VENDOR`. Accepts multiple values in one string, delimited by `,`. |
| `paymentId` | string | no | Filter bills by payment ID. Returns all bills belonging to the same payment. Use a UUID. |
| `purchaseOrderId` | string | no | Filter bills by purchase order. Use a UUID. |
| `vendorId` | string | no | Filter bills by vendor. Use a UUID. |
| `isAccountingSyncEnabled` | boolean | no | Filter bills by whether they are configured to sync to the ERP. Set to true to return only bills that will sync, or false to return only bills excluded from ERP sync. |
| `isPaymentSyncReady` | boolean | no | Filter by payment accounting export readiness, independently of payment_status. Omit to return bills regardless of payment readiness. |
| `approvalStatus` | list | no | List bills of the provided bill approval status. Note that this is separate from the approval status for payment release. One of: `APPROVED`, `INITIALIZED`, `PENDING`, `REJECTED`, `TERMINATED`. |
| `paymentMethod` | list | no | List bills of the provided payment method. One of: `ACH`, `CARD`, `CHECK`, `CRYPTO_WALLET_TRANSFER`, `DOMESTIC_WIRE`, `INTERNATIONAL`, `LOCAL_BANK_TRANSFER`, `ONE_TIME_CARD`, `ONE_TIME_CARD_DELIVERY`, `PAID_MANUALLY`, `SWIFT`. |
| `paymentStatus` | list | no | List bills of the provided payment status. One of: `OPEN`, `PAID`. |
| `syncStatus` | list | no | List bills of the provided sync status. One of: `BILL_AND_PAYMENT_SYNCED`, `BILL_SYNCED`, `NOT_SYNCED`. |
| `syncReady` | boolean | no | Only show bills that are ready to sync to ERP, if set to True |
| `paymentDetailsMissing` | boolean | no | Set to true to return only bills that are missing payment details (e.g., vendor bank account, payment method). When not provided or false, no payment-details filter is applied. |
| `isArchived` | boolean | no | Show archived (deleted) bills instead of active bills. Defaults to False. |
| `fromCreatedAt` | string | no | Shows only bills with a created_at on or after this date. Use an ISO 8601 timestamp. |
| `toCreatedAt` | string | no | Shows only bills with a created_at on or before this date. Use an ISO 8601 timestamp. |
| `fromDueDate` | string | no | Shows only bills with a due_at on or after this date. Use an ISO 8601 timestamp. |
| `toDueDate` | string | no | Shows only bills with a due_at on or before this date. Use an ISO 8601 timestamp. |
| `fromIssuedDate` | string | no | Shows only bills with a issued_at on or after this date. Use an ISO 8601 timestamp. |
| `toIssuedDate` | string | no | Shows only bills with a issued_at on or before this date. Use an ISO 8601 timestamp. |
| `fromPaidAt` | string | no | Shows only bills with a paid_at on or after this date. Use an ISO 8601 timestamp. |
| `toPaidAt` | string | no | Shows only bills with a paid_at on or before this date. Use an ISO 8601 timestamp. |
| `fromPaymentDate` | string | no | Shows only bills with a payment_date on or after this date. Note: this filter is not supported for card payments and `from_due_date` should be used instead, which will be the equivalent as the payment date after support is added. Use YYYY-MM-DD. |
| `toPaymentDate` | string | no | Shows only bills with a payment_date on or before this date. Note: this filter is not supported for card payments and `to_due_date` should be used instead, which will be the equivalent as the payment date after support is added. Use YYYY-MM-DD. |
| `minAmount` | number | no | Shows only bills with an amount greater than or equal to this value. |
| `maxAmount` | number | no | Shows only bills with an amount less than or equal to this value. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `GET bills` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-bills.md) for the provider-specific parameters and requirements.

