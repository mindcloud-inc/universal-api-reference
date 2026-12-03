# List All Workflow Steps with MindCloud

## Endpoint

- **Method:** `GET`
- **Path:** `/v2/workflow-steps`
- **Base URL:** `https://connect.mindcloud.co`
- **Official documentation:** [List All Workflow Steps](https://mindcloud.co/docs/api/rest/actions/list-all-workflow-steps)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workflowId` | query | `list<string>` | no | Only steps of this workflow. |
| `isTrigger` | query | `boolean` | no | True for triggers only, false for steps only. |
| `operation` | query | `list<string>` | no | Only steps whose action does this to records in its app. Accepted values: `create`, `delete`, `read`, `update`. |
| `appSlug` | query | `string` | no | Only steps that run this app or built-in type. |
