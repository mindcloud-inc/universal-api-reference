# List Hourly Workflow Activity with MindCloud

## Endpoint

- **Method:** `GET`
- **Path:** `/v2/workflow-activity/hourly`
- **Base URL:** `https://connect.mindcloud.co`
- **Official documentation:** [List Hourly Workflow Activity](https://mindcloud.co/docs/api/rest/actions/list-workflow-activity-hourly)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workflowId` | query | `list<string>` | no | Only rows of this workflow. |
| `from` | query | `string` | no | First hour of the window: an ISO 8601 date-time with a zone, or YYYY-MM-DD (midnight UTC). Defaults to 23 hours before the last hour. |
| `to` | query | `string` | no | Last hour of the window, included: an ISO 8601 date-time with a zone, or YYYY-MM-DD (the whole UTC day). Defaults to the current hour. A window covers at most 7 days. |
