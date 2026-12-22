# Create GL Account with ServiceTitan

Creates a new General Ledger account

## Endpoint

- **Method:** `POST`
- **Path:** `accounting/v2/tenant/{tenant}/gl-accounts`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Create GL Account](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_CreateAccount)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `name` | body | `string` | no |
| `number` | body | `string` | no |
| `description` | body | `string` | no |
| `type` | body | `string` | no |
| `subtype` | body | `string` | no |
| `externalId` | body | `string` | no |
