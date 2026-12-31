# Update Dimension Lines with Microsoft Dynamics 365 BC

## Endpoint

- **Method:** `PATCH`
- **Path:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/v2.0/companies(:companyId)/:objectType(:objectId)/dimensionSetLines(:dimensionSetLineId)`
- **Base URL:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/`
- **API:** REST

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `companyId` | path | `list` | no |
| `objectId` | path | `list` | no |
| `valueCode` | body | `string` | no |
| `dimensionSetLineId` | path | `string` | no |
| `objectType` | path | `string` | no |
