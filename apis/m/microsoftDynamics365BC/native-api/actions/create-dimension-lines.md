# Create Dimension Lines with Microsoft Dynamics 365 BC

## Endpoint

- **Method:** `POST`
- **Path:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/v2.0/companies(:companyId)/salesInvoices(:invoiceId)/dimensionSetLines`
- **Base URL:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/`
- **API:** REST

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `companyId` | path | `list` | no |
| `invoiceId` | path | `list` | no |
| `code` | body | `string` | no |
| `valueCode` | body | `string` | no |
