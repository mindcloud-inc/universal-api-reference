# Get Project by ID with Acumatica

## Endpoint

- **Method:** `GET`
- **Path:** `/:projectId`
- **Base URL:** `{uRL}`
- **Official documentation:** [Get Project by ID](https://help.acumatica.com/(W(5))/Help?ScreenId=ShowWiki&pageid=56831ee7-14b0-45ef-8207-dace30beb2cb)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `$select` | query | `string` | no | Comma-separated fields. For project dates, manager and billing rule, include ProjectID,ProjectProperties,BillingAndAllocationSettings and expand both linked entities. |
| `$expand` | query | `string` | no | Comma-separated linked entities. Expand ProjectProperties for StartDate, EndDate and ProjectManager. Expand BillingAndAllocationSettings for BillingRule. Include both in select when restricting fields. |
| `projectId` | path | `string` | yes | The ID of a project to retrieve. Provided when you list Projects. Use the links.self property. Example: /entity/Default/23.200.001/Project/e7d81cfc-f596-ef11-8361-0646c1159ab3 |
