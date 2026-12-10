# List Vendors with ServiceTitan

Retrieves vendors from ServiceTitan.

## Endpoint

- **Method:** `GET`
- **Path:** `inventory/v2/tenant/{tenant}/vendors`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [List Vendors](https://developer.servicetitan.io/api-details/#api=tenant-inventory-v2&operation=Vendors_GetList)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `ids` | query | `string` | no | — |
| `name` | query | `string` | no | Returns vendors whose name contains the supplied value (partial, case-insensitive match). |
| `customField.Fields[0].Key` | query | `string` | no | Name of a vendor custom field to filter by (e.g. Foundation ID). Use together with Custom Field Value. |
| `customField.Fields[0].Value` | query | `string` | no | Value the custom field must have (e.g. 10565). Use together with Custom Field Name. |
| `customField.Operator` | query | `string` | no | How to combine more than one custom field filter: And or Or. |
| `active` | query | `string` | no | — |
| `createdBefore` | query | `string` | no | — |
| `createdOnOrAfter` | query | `string` | no | — |
| `externalDataApplicationGuid` | query | `string` | no | — |
| `externalDataKey` | query | `string` | no | — |
| `externalDataValues` | query | `string` | no | — |
| `includeTotal` | query | `boolean` | no | — |
| `modifiedBefore` | query | `string` | no | — |
| `modifiedOnOrAfter` | query | `string` | no | — |
| `sort` | query | `string` | no | — |
