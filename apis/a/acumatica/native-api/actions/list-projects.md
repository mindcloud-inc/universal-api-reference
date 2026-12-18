# List Projects with Acumatica

## Endpoint

- **Method:** `GET`
- **Path:** `/entity/:wse/:version/Project`
- **Base URL:** `{uRL}`
- **Official documentation:** [List Projects](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Basic-Requests/Retrieve-Records-with-Attributes)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `wse` | path | `string` | yes | — |
| `version` | path | `string` | yes | — |
| `$expand` | query | `string` | no | Comma-separated linked entities. Expand ProjectProperties for StartDate, EndDate and ProjectManager. Expand BillingAndAllocationSettings for BillingRule. Include both in select when restricting fields. |
| `$select` | query | `string` | no | Comma-separated fields. For project dates, manager and billing rule, include ProjectID,ProjectProperties,BillingAndAllocationSettings and expand both linked entities. |
| `$filter` | query | `string` | no | — |
