# <img src="https://images.mindcloud.co/apps/icons/omnara_1775677798210.png" alt="Omnara logo" width="28" height="28"> Omnara: Universal API

Omnara is a coding-agent orchestration platform for managing users, sessions, workspaces, machines, and worktrees over a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/omnara/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 49
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://omnara.com
- **Vendor API docs:** https://docs.omnara.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Profile](actions/get-current-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omnara/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (49)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create PAT](actions/create-pat.md) | create |  |
| [Delete PAT](actions/delete-pat.md) | delete |  |
| [List PATs](actions/list-pa-ts.md) | read |  |

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [Ensure Worktree](actions/ensure-worktree.md) | create |  |
| [Get Worktree](actions/get-worktree.md) | read |  |
| [Init Worktree Checkpoint](actions/init-worktree-checkpoint.md) | create |  |
| [List Workspace Worktrees](actions/list-workspace-worktrees.md) | read |  |
| [Migrate Worktree](actions/migrate-worktree.md) | update |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [List Machines](actions/list-machines.md) | read |  |
| [Register Machine](actions/register-machine.md) | create |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Check Base Ref Bundle Exists](actions/check-base-ref-bundle-exists.md) | read |  |
| [Check Head Ref Bundle Exists](actions/check-head-ref-bundle-exists.md) | read |  |
| [Get Base Ref Upload Url](actions/get-base-ref-upload-url.md) | create |  |
| [Get Checkpoint Download Urls](actions/get-checkpoint-download-urls.md) | create |  |
| [Get Checkpoint Upload Urls](actions/get-checkpoint-upload-urls.md) | create |  |
| [Get Sync Download Url](actions/get-sync-download-url.md) | create |  |
| [Get Sync Upload Url](actions/get-sync-upload-url.md) | create |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Queued Message](actions/cancel-queued-message.md) | delete |  |
| [Get Agent Session Messages](actions/get-agent-session-messages.md) | read |  |
| [Mark Agent Session Read](actions/mark-agent-session-read.md) | update |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Session](actions/create-user-session.md) | create |  |
| [Delete User Session](actions/delete-user-session.md) | delete |  |
| [Get Agent Session Detail](actions/get-agent-session-detail.md) | read |  |
| [Get User Session Detail](actions/get-user-session-detail.md) | read |  |
| [Import Claude Session](actions/import-claude-session.md) | create |  |
| [Launch Workspace Session](actions/launch-workspace-session.md) | create |  |
| [Refresh Relay Token](actions/refresh-relay-token.md) | update |  |
| [Register Relay Instance](actions/register-relay-instance.md) | create |  |
| [Restart User Session](actions/restart-user-session.md) | update |  |
| [Set User Session Worktree](actions/set-user-session-worktree.md) | update |  |
| [Stop User Session](actions/stop-user-session.md) | update |  |
| [Update User Session](actions/update-user-session.md) | update |  |

### Sync States

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sync State](actions/get-sync-state.md) | read |  |
| [List Sync Checkpoints](actions/list-sync-checkpoints.md) | read |  |
| [Update Checkpoint Sync Status](actions/update-checkpoint-sync-status.md) | update |  |
| [Update Sync State](actions/update-sync-state.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Settings](actions/get-full-settings.md) | read |  |
| [Update User Settings](actions/update-user-settings.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Account](actions/delete-user-account.md) | delete |  |
| [Get Current User Profile](actions/get-current-user-profile.md) | read |  |
| [Get Session](actions/get-session.md) | read |  |
| [Sync User](actions/sync-user.md) | update |  |
| [Update Current User Profile](actions/update-current-user-profile.md) | update |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Enable Workspace Sync](actions/enable-workspace-sync.md) | update |  |
| [Ensure Workspace](actions/ensure-workspace.md) | create |  |
| [Get Workspace By Id](actions/get-workspace-by-id.md) | read |  |
| [Get Workspace By Path](actions/get-workspace-by-path.md) | read |  |
| [Update Workspace Config](actions/update-workspace-config.md) | update |  |

