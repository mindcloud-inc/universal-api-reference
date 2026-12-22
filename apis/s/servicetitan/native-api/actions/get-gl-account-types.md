# Get GL Account Types with ServiceTitan

Retrieves General Ledger account types that match the given criteria

## Endpoint

- **Method:** `GET`
- **Path:** `accounting/v2/tenant/{tenant}/gl-accounts/types`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get GL Account Types](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_GetTypeList)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `ids` | query | `string` | no | Comma-delimited list of account type IDs, maximum 50 items |
| `names` | query | `string` | no | Comma-delimited list of account type names, maximum 50 items |
| `active` | query | `list<string>` | no | What kind of items should be returned (only active items will be returned by default) |
