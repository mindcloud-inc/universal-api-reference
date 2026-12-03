# List All Runs with MindCloud

## Endpoint

- **Method:** `GET`
- **Path:** `/v2/runs`
- **Base URL:** `https://connect.mindcloud.co`
- **Official documentation:** [List All Runs](https://mindcloud.co/docs/api/rest/actions/list-all-runs)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workflowId` | query | `list<string>` | no | Only runs of this workflow. |
| `status` | query | `list<string>` | no | Only runs with this status. Accepted values: `cancelled`, `cancelling`, `failed`, `finished`, `interrupted`, `limitExceeded`, `running`, `waiting`. |
| `from` | query | `string` | no | Only runs that started at or after this time, within the last 7 days: YYYY-MM-DD (midnight UTC) or an ISO 8601 date-time with a zone. Defaults to midnight UTC 7 days ago. |
| `perWorkflow` | query | `number` | no | Only the newest N runs of each workflow, 1 to 100. Pages through every workflow's latest runs with no 200-run cap; rows come grouped by workflow. |
| `updatedFrom` | query | `string` | no | Only runs that changed at or after this time (ISO 8601 with a zone): started, made progress or finished. With Per Workflow, any time in the last 7 days; without it, the last 2 hours. |
