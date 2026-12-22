# <img src="https://images.mindcloud.co/apps/icons/e2b_1776099305565.png" alt="E2B logo" width="28" height="28"> E2B: Universal API

E2B provides secure cloud sandboxes, templates, volumes, and team metrics for AI agent and developer automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/e2B/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://e2b.dev
- **Vendor API docs:** https://e2b.dev/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sandboxes](actions/list-sandboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e2B/actions/list-sandboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Sandbox

| Action | Operation | Description |
| --- | --- | --- |
| [Connect To Sandbox](actions/connect-to-sandbox.md) | read | Retrieves sandbox details from E2B and resumes it if paused. |
| [Create Sandbox](actions/create-sandbox.md) | create | Creates a sandbox from a template in E2B. |
| [Delete Sandbox](actions/delete-sandbox.md) | delete | Deletes a sandbox from E2B. |
| [Get Sandbox](actions/get-sandbox.md) | read | Retrieves details for a sandbox from E2B. |
| [List Sandboxes](actions/list-sandboxes.md) | read | Retrieves a list of running sandboxes from E2B. |
| [List Sandboxes V2](actions/list-sandboxes-v2.md) | read | Retrieves a list of sandboxes from E2B. |
| [Pause Sandbox](actions/pause-sandbox.md) | update | Pauses a sandbox in E2B. |
| [Refresh Sandbox](actions/refresh-sandbox.md) | update | Refreshes a sandbox in E2B, extending its time to live. |
| [Resume Sandbox](actions/resume-sandbox.md) | update | Resumes a sandbox in E2B. |
| [Set Sandbox Timeout](actions/set-sandbox-timeout.md) | update | Sets a sandbox timeout in E2B. |

### Sandbox Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sandbox Logs V2](actions/get-sandbox-logs-v2.md) | read | Retrieves logs for a sandbox from E2B. |

### Sandbox Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sandbox Metrics](actions/get-sandbox-metrics.md) | read | Retrieves metrics for a sandbox from E2B. |
| [List Sandbox Metrics](actions/list-sandbox-metrics.md) | read | Retrieves metrics for sandboxes from E2B. |

### Sandbox Network

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sandbox Network](actions/update-sandbox-network.md) | update | Updates sandbox network settings in E2B. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sandbox Snapshot](actions/create-sandbox-snapshot.md) | create | Creates a snapshot from a sandbox in E2B. |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves a list of snapshots from E2B. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in E2B. |
| [Create Template V3](actions/create-template-v3.md) | create | Creates a new template in E2B. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from E2B. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from E2B. |
| [Get Template By Alias](actions/get-template-by-alias.md) | read | Finds a template in E2B by alias. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from E2B. |
| [Rebuild Template](actions/rebuild-template.md) | update | Rebuilds a template in E2B. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in E2B. |
| [Update Template V2](actions/update-template-v2.md) | update | Updates an existing template in E2B. |

### Template Build

| Action | Operation | Description |
| --- | --- | --- |
| [Get Build Status](actions/get-build-status.md) | read | Retrieves template build status from E2B. |
| [Start Build](actions/start-build.md) | update | Starts a template build in E2B. |
| [Start Build V2](actions/start-build-v2.md) | update | Starts a template build in E2B. |

### Template Build Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Build Logs](actions/get-build-logs.md) | read | Retrieves logs for a template build from E2B. |

### Template Build Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Build Upload Link](actions/get-build-upload-link.md) | read | Retrieves a build upload link from E2B. |

### Template Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Tags](actions/assign-tags.md) | create | Assigns tags to a template build in E2B. |
| [Delete Tags](actions/delete-tags.md) | delete | Deletes tags from templates in E2B. |
| [List Template Tags](actions/list-template-tags.md) | read | Retrieves a list of template tags from E2B. |

### Volume

| Action | Operation | Description |
| --- | --- | --- |
| [Create Volume](actions/create-volume.md) | create | Creates a new team volume in E2B. |
| [Delete Volume](actions/delete-volume.md) | delete | Deletes a team volume from E2B. |
| [Get Volume](actions/get-volume.md) | read | Retrieves a team volume from E2B. |
| [List Volumes](actions/list-volumes.md) | read | Retrieves a list of team volumes from E2B. |

