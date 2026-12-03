# Mark Invoice as Exported with ServiceTitan

Update Invoice record.

## Endpoint

- **Method:** `POST`
- **Path:** `accounting/v2/tenant/{tenant}/invoices/markasexported`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Mark Invoice as Exported](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_MarkAsExported)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `data[]` | body | `array<object>` | yes | [   {     "invoiceId": 0,     "externalId": "string",     "externalMessage": "string"   } ] |
