# Create Lead with Acumatica

## Endpoint

- **Method:** `PUT`
- **Path:** `/entity/{endpointName}/{endpointVersion}/Lead`
- **Base URL:** `{uRL}`
- **Official documentation:** [Create Lead](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Lead/Create-a-Lead)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `FirstName` | body | `object` | no |
| `FirstName.value` | body | `string` | no |
| `LastName` | body | `object` | no |
| `LastName.value` | body | `string` | no |
| `Email` | body | `object` | no |
| `Email.value` | body | `string` | no |
