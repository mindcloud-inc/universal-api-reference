# Add AR Adjustment with Viewpoint Vista

## Endpoint

- **Method:** `POST`
- **Path:** `v1/direct/subscribers/{subscriberCode}/vista/ar/2/data/batch_entries/actions/add_adjustment`
- **Base URL:** `https://api.xchange.trimble.com/connect/`
- **API:** REST
- **Official documentation:** [Add AR Adjustment](https://direct-api.xchange.trimble.com/reference/post-directsubscriberssubscriber_codevistaar2databatch_entriesactionsadd_adjustment)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `Co` | body | `number` | yes | Vista AR company. |
| `Mth` | body | `string` | yes | Posting month of the AR batch. Format: YYYY-MM-01. |
| `BatchId` | body | `number` | yes | AR invoice batch ID. Key to ar/batches(Co, Mth, BatchId). |
| `TransDate` | body | `string` | yes | Adjustment transaction date. Format: YYYY-MM-DD. |
| `Invoice` | body | `string` | yes | Number of the original invoice being adjusted (max 10 characters). Maximum length: 10. |
| `AppliedMth` | body | `string` | yes | Month of the original invoice transaction. Format: YYYY-MM-01. |
| `AppliedTrans` | body | `number` | yes | ARTrans of the original invoice transaction. |
| `Description` | body | `string` | no | Header description. |
| `Notes` | body | `string` | no | Optional notes. |
| `LineItems[]` | body | `array` | yes | Adjustment lines. At least one is required. |
| `LineItems[].ARLine` | body | `number` | no | Line number on the original invoice. |
| `LineItems[].LineType` | body | `string` | yes | Line type (for example O or C). |
| `LineItems[].Description` | body | `string` | no | Line description. |
| `LineItems[].GLAcct` | body | `string` | no | GL account for the line. |
| `LineItems[].__BaseAmount` | body | `string` | no | Adjustment amount for the line, as a decimal string. |
| `__custom_fields` | body | `object` | no | User-defined values to set on the batch transaction header. |
