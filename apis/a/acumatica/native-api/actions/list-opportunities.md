# List Opportunities with Acumatica

## Endpoint

- **Method:** `GET`
- **Path:** `/entity/{endpointName}/{endpointVersion}/Opportunity`
- **Base URL:** `{uRL}`
- **Official documentation:** [List Opportunities](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Basic-Requests/Retrieve-Records-by-Conditions)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `$select` | query | `string` | no | Comma-separated fields. WeightTotal can be empty on a list even when the record has a weighted amount. If empty, use Get Opportunity with the row's id and select WeightTotal. Do not treat a blank value as zero. |
| `$expand` | query | `string` | no | Comma-separated detail or linked entities to expand. |
| `$filter` | query | `string` | no | Acumatica OData filter expression used to qualify returned records. |
| `$custom` | query | `string` | no | Comma-separated custom fields to return. |
