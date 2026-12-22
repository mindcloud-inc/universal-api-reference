# Get GL Accounts with ServiceTitan

Retrieves General Ledger accounts that match the given criteria

## Endpoint

- **Method:** `GET`
- **Path:** `accounting/v2/tenant/{tenant}/gl-accounts`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Get GL Accounts](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_GetList)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `active` | query | `list<string>` | no | — |
| `ids` | query | `string` | no | Comma-delimited list of account IDs, maximum 50 items Send multiple values as a array. |
| `names` | query | `string` | no | Comma-delimited list of account names, maximum 50 items Send multiple values as a string. |
| `numbers` | query | `string` | no | Comma-delimited list of account numbers, maximum 50 items Send multiple values as a array. |
| `types` | query | `string` | no | Comma-delimited list of account types, maximum 50 items. Send multiple values as a array. |
| `subtypes` | query | `string` | no | Comma-delimited list of account subtypes, maximum 50 items Send multiple values as a array. |
| `description` | query | `string` | no | A substring that must be contained in the account description |
| `source` | query | `list<string>` | no | Account source Values: [Undefined, AccountingSystem, ManuallyCreated, PublicApi] |
| `modifiedBefore` | query | `string` | no | Return items modified before certain date/time (in UTC) |
| `modifiedOnOrAfter` | query | `string` | no | Return items modified on or after certain date/time (in UTC) |
| `createdBefore` | query | `string` | no | Return items created before certain date/time (in UTC) |
| `createdOnOrAfter` | query | `string` | no | Return items created on or after certain date/time (in UTC) |
| `isIntacctGroup` | query | `boolean` | no | Set to true to retrieve Intacct group accounts only |
| `isIntacctBankAccount` | query | `boolean` | no | Set to true to retrieve Intacct bank accounts only |
| `includeTotal` | query | `boolean` | no | Whether total count should be returned |
