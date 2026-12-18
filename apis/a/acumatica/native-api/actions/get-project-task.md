# Get Project Task with Acumatica

## Endpoint

- **Method:** `GET`
- **Path:** `/entity/{endpointName}/{endpointVersion}/ProjectTask/:id`
- **Base URL:** `{uRL}`
- **Official documentation:** [Get Project Task](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Basic-Requests/Retrieve-a-Record-by-ID)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | yes | The Acumatica entity ID (GUID) returned in the record's id field. |
| `$select` | query | `string` | no | Comma-separated fields. For task dates, include Properties in select and set expand to Properties. |
| `$expand` | query | `string` | no | Comma-separated linked entities. Expand Properties for PlannedEndDate (scheduled due date) and EndDate (actual finish). A task may have no planned end date. |
| `$custom` | query | `string` | no | Comma-separated custom fields to return. |
