# Search By Generic Inquiry with Acumatica

Retrieves results from an Acumatica Generic Inquiry exposed through OData.

## Endpoint

- **Method:** `GET`
- **Path:** `/t/{tenant}/api/odata/gi/:entity`
- **Base URL:** `{uRL}`
- **Official documentation:** [Search By Generic Inquiry](https://beacon.acumatica.com/r/Reporting-Tools-Guide/Managing-Generic-Inquiries/Accessing-the-Exposed-Inquiry-Results-Through-OData/Generic-Inquiry-Access-Through-OData-To-Retrieve-Data-by-Using-a-Custom-Generic-Inquiry?contentId=cc82rZNDKqRONoGHOP9z6w)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entity` | path | `list<string>` | yes | Choose an inquiry exposed via OData on this connection. Check List Generic Inquiry Schemas for its fields, keys and parameterized name. |
| `$select` | query | `string` | no | Comma-separated field names from List Generic Inquiry Schemas, using their exact OData spelling. Omit to return all columns. Send multiple values as a array. |
| `$filter` | query | `string` | no | OData filter expression using exact field names. Do not filter on fields calculated by a formula in the inquiry. |
| `$orderby` | query | `string` | no | Order by OData field names with asc or desc. For paging, include every key from List Generic Inquiry Schemas as a tie-breaker. Avoid formula fields. |
