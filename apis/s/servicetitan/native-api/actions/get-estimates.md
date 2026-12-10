# Get Estimates with ServiceTitan

Retrieve paginated ServiceTitan estimates with project, job, creation and modification date filters, including estimate line items.

## Endpoint

- **Method:** `GET`
- **Path:** `sales/v2/tenant/{tenant}/estimates`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get Estimates](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_GetList)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `jobId` | query | `number` | no | — |
| `soldById` | query | `number` | no | — |
| `soldBefore` | query | `string` | no | — |
| `soldAfter` | query | `string` | no | — |
| `jobNumber` | query | `string` | no | — |
| `projectId` | query | `number` | no | — |
| `createdOnOrAfter` | query | `string` | no | Return estimates created on or after this UTC date/time (ISO 8601). |
| `createdBefore` | query | `string` | no | Return estimates created before this UTC date/time (ISO 8601). |
| `modifiedOnOrAfter` | query | `string` | no | Return estimates modified on or after this UTC date/time (ISO 8601). |
| `modifiedBefore` | query | `string` | no | Return estimates modified before this UTC date/time (ISO 8601). |
