# <img src="https://images.mindcloud.co/apps/icons/daytona-icon_1776269865430.png" alt="Daytona logo" width="28" height="28"> Daytona: Universal API

Daytona provides secure, on-demand cloud development sandboxes for running code, managing environments, and operating developer infrastructure.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/daytona/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.daytona.io
- **Vendor API docs:** https://www.daytona.io/docs/tools/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current API Key](actions/get-current-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-current-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current API Key](actions/get-current-api-key.md) | read | Retrieves the current API key details from Daytona. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Regions](actions/list-available-regions.md) | read | Retrieves the available regions from Daytona. |
| [List Shared Regions](actions/list-shared-regions.md) | read | Retrieves the shared regions from Daytona. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sandbox Backup](actions/create-sandbox-backup.md) | create | Creates a sandbox backup in Daytona. |
| [Create Sandbox Snapshot](actions/create-sandbox-snapshot.md) | create | Creates a snapshot from a sandbox in Daytona. |
| [Create Sandbox SSH Access](actions/create-sandbox-ssh-access.md) | create | Creates sandbox SSH access in Daytona. |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a new snapshot in Daytona. |
| [Create Volume](actions/create-volume.md) | create | Creates a new volume in Daytona. |
| [Delete Volume](actions/delete-volume.md) | delete | Deletes an existing volume from Daytona. |
| [Get Port Preview URL](actions/get-port-preview-url.md) | read | Retrieves a sandbox port preview URL from Daytona. |
| [Get Sandbox Build Logs URL](actions/get-sandbox-build-logs-url.md) | read | Retrieves the sandbox build logs URL from Daytona. |
| [Get Sandbox Metrics](actions/get-sandbox-metrics.md) | read | Retrieves sandbox metrics from Daytona. |
| [Get Sandbox Region Quota](actions/get-sandbox-region-quota.md) | read | Retrieves the sandbox region quota from Daytona. |
| [Get Sandbox Toolbox Proxy URL](actions/get-sandbox-toolbox-proxy-url.md) | read | Retrieves the sandbox toolbox proxy URL from Daytona. |
| [Get Signed Port Preview URL](actions/get-signed-port-preview-url.md) | read | Retrieves a signed sandbox port preview URL from Daytona. |
| [Get Snapshot](actions/get-snapshot.md) | read | Retrieves snapshot details from Daytona. |
| [Get Snapshot Build Logs URL](actions/get-snapshot-build-logs-url.md) | read | Retrieves the snapshot build logs URL from Daytona. |
| [Get Volume](actions/get-volume.md) | read | Retrieves volume details from Daytona. |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves all snapshots from Daytona. |
| [List Volumes](actions/list-volumes.md) | read | Retrieves all volumes from Daytona. |
| [Revoke Sandbox SSH Access](actions/revoke-sandbox-ssh-access.md) | delete | Revokes sandbox SSH access in Daytona. |
| [Validate Sandbox SSH Access](actions/validate-sandbox-ssh-access.md) | read | Validates sandbox SSH access in Daytona. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Sandbox](actions/archive-sandbox.md) | update | Archives a sandbox in Daytona. |
| [Create Sandbox](actions/create-sandbox.md) | create | Creates a new sandbox in Daytona. |
| [Delete Sandbox](actions/delete-sandbox.md) | delete | Deletes an existing sandbox from Daytona. |
| [Get Sandbox](actions/get-sandbox.md) | read | Retrieves sandbox details from Daytona. |
| [List Sandboxes Paginated](actions/list-sandboxes-paginated.md) | read | Retrieves a paginated list of sandboxes from Daytona. |
| [Recover Sandbox](actions/recover-sandbox.md) | update | Recovers a sandbox from an error state in Daytona. |
| [Replace Sandbox Labels](actions/replace-sandbox-labels.md) | update | Replaces sandbox labels in Daytona. |
| [Set Sandbox Autostop Interval](actions/set-sandbox-autostop-interval.md) | update | Updates the sandbox autostop interval in Daytona. |
| [Start Sandbox](actions/start-sandbox.md) | update | Starts or resumes a sandbox in Daytona. |
| [Stop Sandbox](actions/stop-sandbox.md) | update | Stops a sandbox in Daytona. |
| [Update Sandbox Public Status](actions/update-sandbox-public-status.md) | update | Updates the sandbox public status in Daytona. |

