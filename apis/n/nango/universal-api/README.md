# <img src="https://images.mindcloud.co/apps/icons/nango-icon-square_1776264161637.png" alt="Nango logo" width="28" height="28"> Nango: Universal API

Use the Nango HTTP API to manage integrations, connections, syncs, actions, proxy calls, and environment data for a Nango workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nango/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nango.dev
- **Vendor API docs:** https://nango.dev/docs/reference/api/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Integrations](actions/list-integrations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nango/actions/list-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Action](actions/trigger-action.md) | create |  |

### Action Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Action Result](actions/get-async-action-result.md) | read |  |

### Connect Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connect Session](actions/create-connect-session.md) | create |  |
| [Create Reconnect Session](actions/create-reconnect-session.md) | create |  |
| [Delete Connect Session](actions/delete-connect-session.md) | delete |  |
| [Get Connect Session](actions/get-connect-session.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Connection (Deprecated)](actions/delete-connection-deprecated.md) | delete |  |
| [Get Connection With Credentials (Deprecated)](actions/get-connection-deprecated.md) | read |  |
| [Import Connection (Deprecated)](actions/import-connection-deprecated.md) | create |  |
| [List Connections (Deprecated)](actions/list-connections-deprecated.md) | read |  |
| [Patch Connection](actions/patch-connection.md) | update |  |
| [Set Connection Metadata](actions/set-connection-metadata.md) | create |  |
| [Set Connection Metadata Bulk (Deprecated)](actions/set-connection-metadata-bulk-deprecated.md) | create |  |
| [Set Connections Metadata](actions/set-connections-metadata.md) | create |  |
| [Update Connection Metadata](actions/update-connection-metadata.md) | update |  |
| [Update Connection Metadata Bulk (Deprecated)](actions/update-connection-metadata-bulk-deprecated.md) | update |  |
| [Update Connections Metadata](actions/update-connections-metadata.md) | update |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Connection](actions/delete-connection.md) | delete |  |
| [Get Connection](actions/get-connection.md) | read |  |
| [Import Connection](actions/import-connection.md) | create |  |
| [List Connections](actions/list-connections.md) | read |  |

### Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List Environment Variables](actions/list-environment-variables.md) | read |  |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration (Config)](actions/create-integration-config.md) | create |  |
| [Delete Integration (Config)](actions/delete-integration-config.md) | delete |  |
| [Get Integration (Config)](actions/get-integration-config.md) | read |  |
| [List Integrations (Config)](actions/list-integrations-config.md) | read |  |
| [Update Integration (Config)](actions/update-integration-config.md) | update |  |

### Integration Functions Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Functions Config](actions/get-integration-functions-config.md) | read |  |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration](actions/create-integration.md) | create |  |
| [Delete Integration](actions/delete-integration.md) | delete |  |
| [Get Integration](actions/get-integration.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |
| [Update Integration](actions/update-integration.md) | update |  |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get Provider](actions/get-provider.md) | read |  |
| [List Providers](actions/list-providers.md) | read |  |

### Proxy Request

| Action | Operation | Description |
| --- | --- | --- |
| [Proxy DELETE](actions/proxy-delete.md) | delete |  |
| [Proxy GET](actions/proxy-get.md) | read |  |
| [Proxy PATCH](actions/proxy-patch.md) | update |  |
| [Proxy POST](actions/proxy-post.md) | create |  |
| [Proxy PUT](actions/proxy-put.md) | update |  |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Records](actions/get-records.md) | read |  |
| [Get Sync Records](actions/get-sync-records.md) | read |  |
| [Prune Records](actions/prune-records.md) | update |  |

### Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sync Status](actions/get-sync-status.md) | read |  |
| [Pause Sync](actions/pause-sync.md) | update |  |
| [Start Sync](actions/start-sync.md) | create |  |
| [Trigger Sync](actions/trigger-sync.md) | create |  |
| [Update Connection Frequency](actions/update-connection-frequency.md) | update |  |

### Sync Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sync Variant](actions/create-sync-variant.md) | create |  |
| [Delete Sync Variant](actions/delete-sync-variant.md) | delete |  |

