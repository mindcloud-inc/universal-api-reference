# Create Invoice Items Document No ODataV4 with Microsoft Dynamics 365 BC

## Endpoint

- **Method:** `POST`
- **Path:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/ODataV4/Company(:company)/MindcloudItemCard`
- **Base URL:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/`
- **API:** REST

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `company` | path | `list` | no |
| `No` | body | `string` | no |
| `Base_Unit_Of_Measure` | body | `string` | no |
| `Costing_Method` | body | `string` | no |
| `Description` | body | `string` | no |
| `Type` | body | `string` | no |
| `Tax_Group_Code` | body | `string` | no |
| `Unit_Price` | body | `number` | no |
| `Unit_Cost` | body | `number` | no |
| `Gen_Prod_Posting_Group` | body | `string` | no |
| `Inventory_Posting_Group` | body | `string` | no |
