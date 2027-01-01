# List Purchase Orders with Ramp

## Endpoint

- **Method:** `GET`
- **Path:** `purchase-orders`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [List Purchase Orders](https://docs.ramp.com/developer-api/v1/api/purchase-orders#get-developer-v1-purchase-orders)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `creation_source` | query | `list` | no | Creation source of the purchase order. Accepted values: `ACCOUNTING_PROVIDER`, `DEVELOPER_API`, `EXTERNAL_IMPORT`, `RAMP`. |
| `from_created_at` | query | `string` | no | Filter for purchase orders that were requested after the given date. Use an ISO 8601 timestamp. |
| `to_created_at` | query | `string` | no | Filter for purchase orders that were requested before the given date. Use an ISO 8601 timestamp. |
| `external_id` | query | `string` | no | Filter purchase orders by exact external ID. |
| `remote_id` | query | `string` | no | Filter purchase orders by exact remote ID from the connected accounting provider. |
| `receipt_status` | query | `list` | no | Receipt status of the purchase order. Accepted values: `FULLY_RECEIVED`, `NOT_RECEIVED`, `OVER_RECEIVED`, `PARTIALLY_RECEIVED`. |
| `entity_id` | query | `string` | no | Unique identifier for the associated business entity. Use a UUID. |
| `spend_request_id` | query | `string` | no | Unique identifier for the spend request associated with the purchase order. Use a UUID. |
| `three_way_match_enabled` | query | `boolean` | no | Whether three-way match is enabled for the purchase order. |
| `include_archived` | query | `boolean` | no | Whether to include archived purchase orders. By default, include_archived is false. |
