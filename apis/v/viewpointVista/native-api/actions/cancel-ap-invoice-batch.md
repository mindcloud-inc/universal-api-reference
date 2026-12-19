# Cancel AP Invoice Batch with Viewpoint Vista

## Endpoint

- **Method:** `POST`
- **Path:** `v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batches/actions/cancel`
- **Base URL:** `https://api.xchange.trimble.com/connect/`
- **API:** REST
- **Official documentation:** [Cancel AP Invoice Batch](https://direct-api.xchange.trimble.com/reference/post-directsubscriberssubscriber_codevistaap2datainv_batchesactionscancel)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `Co` | body | `number` | yes | Enter the Vista company number from 1 to 255. |
| `Mth` | body | `string` | yes | Use the first day of the batch accounting month in YYYY-MM-01 format. |
| `BatchId` | body | `number` | yes | ID of the invoice batch to cancel. Cancellation fails if another user has locked the batch. |
| `__clearBatch` | body | `boolean` | no | When enabled, Vista attempts to remove the entries before canceling the batch. Leave off to cancel only an empty batch. |
