# Search People with Fleetworthy

## Endpoint

- **Method:** `POST`
- **Path:** `/people-bulk/search`
- **Base URL:** `https://apis.fleetworthy.com/compliance-api/v1`
- **Official documentation:** [Search People](https://developer.fleetworthy.com/api-details#api=prod-compliance-v1&operation=post-people-bulk-search)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `stringSearch` | body | `string` | no | Search by a person's identifying text. |
| `entitySearch[]` | body | `array<string>` | no | Limit the search to Fleetworthy location IDs. |
| `isActive` | body | `boolean` | no | Enabled searches active people. Disabled searches inactive people. Historical migration records may be inactive. |
| `advancedFilter` | body | `object` | no | Optional Fleetworthy person filter object, such as firstName, lastName, email, or SocialSecurityNumberLastFour. |
| `advancedFilter.personNumber` | body | `string` | no | Fleetworthy person number. Preserve leading zeros, for example 000114092. |
| `advancedFilter.firstName` | body | `string` | no | Match the person's first name. |
| `advancedFilter.lastName` | body | `string` | no | Match the person's last name. |
| `sortBy[]` | body | `array<string>` | no | — |
| `sortDesc[]` | body | `array` | no | Sort directions corresponding to Sort By. Leave empty when no sorting is requested. |
