# Get Estimate with ServiceTitan

Retrieve a ServiceTitan estimate by its required Estimate ID, including status, project and job references, totals, and line-item details.

## Endpoint

- **Method:** `GET`
- **Path:** `sales/v2/tenant/{tenant}/estimates/:estimateId`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get Estimate](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_Get)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `estimateId` | path | `number` | yes |
