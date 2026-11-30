# Get Transfers with ServiceTitan

Get inventory transfers, including lookup by up to 50 IDs, with job links, item quantities and costs.

## Endpoint

- **Method:** `GET`
- **Path:** `inventory/v2/tenant/{tenant}/transfers`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get Transfers](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/Transfers_GetList)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `ids` | query | `string` | no | Comma-separated transfer IDs. Maximum 50 IDs. Example: 104073185,227199336. |
| `jobIds` | query | `string` | no | Comma-separated job IDs associated with the transfers. |
