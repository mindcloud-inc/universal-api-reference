# List Project Tasks with Acumatica

## Endpoint

- **Method:** `GET`
- **Path:** `/entity/{endpointName}/{endpointVersion}/ProjectTask`
- **Base URL:** `{uRL}`
- **Official documentation:** [List Project Tasks](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Basic-Requests/Retrieve-Records-by-Conditions)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `$select` | query | `string` | no | Comma-separated fields. For task dates, include Properties in select and set expand to Properties. |
| `$expand` | query | `string` | no | Comma-separated linked entities. Expand Properties for PlannedEndDate (scheduled due date) and EndDate (actual finish). A task may have no planned end date. |
| `$filter` | query | `string` | no | Acumatica OData filter expression used to qualify returned records. |
| `$custom` | query | `string` | no | Comma-separated custom fields to return. |
