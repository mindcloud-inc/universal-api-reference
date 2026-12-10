# Get Custom Fields For Job with ServiceTitan

Retrieves job custom fields from ServiceTitan.

## Endpoint

- **Method:** `GET`
- **Path:** `/jpm/v2/tenant/{tenant}/jobs/custom-fields/`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get Custom Fields For Job](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_GetCustomFieldTypes)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `createdBefore` | query | `string` | no |
| `createdOnOrAfter` | query | `string` | no |
| `includeTotal` | query | `boolean` | no |
| `modifiedBefore` | query | `string` | no |
| `modifiedOnOrAfter` | query | `string` | no |
| `sort` | query | `string` | no |
