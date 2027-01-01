# List Bills with Ramp

## Endpoint

- **Method:** `GET`
- **Path:** `bills`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [List Bills](https://docs.ramp.com/developer-api/v1/api/bills#get-developer-v1-bills)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entity_id` | query | `string` | no | Filter bills by entity. Use a UUID. |
| `customer_friendly_payment_id` | query | `string` | no | Filter bills by exact customer-friendly payment ID. Returns all bills belonging to the same payment or batch payment. |
| `draft_bill_id` | query | `string` | no | Filter bills by exact draft bill ID. Use a UUID. |
| `invoice_number` | query | `string` | no | Filter bills by exact invoice number. |
| `remote_id` | query | `string` | no | Filter bills by exact remote ID. |
| `accounting_field_selection_id` | query | `string` | no | Filter bills by its accounting field selection. Bills that are coded with this accounting field will be returned. Use a UUID. |
| `status_summaries` | query | `list` | no | Filter by bill status. In Universal API requests, send one status or a comma-separated string of statuses. Accepted values: `APPROVAL_PENDING`, `APPROVAL_REJECTED`, `ARCHIVED`, `AWAITING_PAYMENT`, `AWAITING_RELEASE`, `BLOCKED`, `HELD_BY_PROVIDER`, `ON_HOLD`, `PAYMENT_COMPLETED`, `PAYMENT_DETAILS_MISSING`, `PAYMENT_ERROR`, `PAYMENT_NOT_INSTRUCTED`, `PAYMENT_PROCESSING`, `PAYMENT_READY`, `PAYMENT_SCHEDULED`, `PENDING_VENDOR_APPROVAL`, `TRANSACTION_PENDING`, `WAITING_FOR_TRANSACTION_MATCH`, `WAITING_FOR_TRANSFER_MATCH`, `WAITING_FOR_VENDOR`. Send multiple values as a string separated by `,`. |
| `payment_id` | query | `string` | no | Filter bills by payment ID. Returns all bills belonging to the same payment. Use a UUID. |
| `purchase_order_id` | query | `string` | no | Filter bills by purchase order. Use a UUID. |
| `vendor_id` | query | `string` | no | Filter bills by vendor. Use a UUID. |
| `is_accounting_sync_enabled` | query | `boolean` | no | Filter bills by whether they are configured to sync to the ERP. Set to true to return only bills that will sync, or false to return only bills excluded from ERP sync. |
| `is_payment_sync_ready` | query | `boolean` | no | Filter by payment accounting export readiness, independently of payment_status. Omit to return bills regardless of payment readiness. |
| `approval_status` | query | `list` | no | List bills of the provided bill approval status. Note that this is separate from the approval status for payment release. Accepted values: `APPROVED`, `INITIALIZED`, `PENDING`, `REJECTED`, `TERMINATED`. |
| `payment_method` | query | `list` | no | List bills of the provided payment method. Accepted values: `ACH`, `CARD`, `CHECK`, `CRYPTO_WALLET_TRANSFER`, `DOMESTIC_WIRE`, `INTERNATIONAL`, `LOCAL_BANK_TRANSFER`, `ONE_TIME_CARD`, `ONE_TIME_CARD_DELIVERY`, `PAID_MANUALLY`, `SWIFT`. |
| `payment_status` | query | `list` | no | List bills of the provided payment status. Accepted values: `OPEN`, `PAID`. |
| `sync_status` | query | `list` | no | List bills of the provided sync status. Accepted values: `BILL_AND_PAYMENT_SYNCED`, `BILL_SYNCED`, `NOT_SYNCED`. |
| `sync_ready` | query | `boolean` | no | Only show bills that are ready to sync to ERP, if set to True |
| `payment_details_missing` | query | `boolean` | no | Set to true to return only bills that are missing payment details (e.g., vendor bank account, payment method). When not provided or false, no payment-details filter is applied. |
| `is_archived` | query | `boolean` | no | Show archived (deleted) bills instead of active bills. Defaults to False. |
| `from_created_at` | query | `string` | no | Shows only bills with a created_at on or after this date. Use an ISO 8601 timestamp. |
| `to_created_at` | query | `string` | no | Shows only bills with a created_at on or before this date. Use an ISO 8601 timestamp. |
| `from_due_date` | query | `string` | no | Shows only bills with a due_at on or after this date. Use an ISO 8601 timestamp. |
| `to_due_date` | query | `string` | no | Shows only bills with a due_at on or before this date. Use an ISO 8601 timestamp. |
| `from_issued_date` | query | `string` | no | Shows only bills with a issued_at on or after this date. Use an ISO 8601 timestamp. |
| `to_issued_date` | query | `string` | no | Shows only bills with a issued_at on or before this date. Use an ISO 8601 timestamp. |
| `from_paid_at` | query | `string` | no | Shows only bills with a paid_at on or after this date. Use an ISO 8601 timestamp. |
| `to_paid_at` | query | `string` | no | Shows only bills with a paid_at on or before this date. Use an ISO 8601 timestamp. |
| `from_payment_date` | query | `string` | no | Shows only bills with a payment_date on or after this date. Note: this filter is not supported for card payments and `from_due_date` should be used instead, which will be the equivalent as the payment date after support is added. Use YYYY-MM-DD. |
| `to_payment_date` | query | `string` | no | Shows only bills with a payment_date on or before this date. Note: this filter is not supported for card payments and `to_due_date` should be used instead, which will be the equivalent as the payment date after support is added. Use YYYY-MM-DD. |
| `min_amount` | query | `number` | no | Shows only bills with an amount greater than or equal to this value. |
| `max_amount` | query | `number` | no | Shows only bills with an amount less than or equal to this value. |
