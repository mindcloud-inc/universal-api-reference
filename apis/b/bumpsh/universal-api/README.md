# <img src="https://images.mindcloud.co/apps/icons/bumpsh_1776343053197.png" alt="Bump.sh logo" width="28" height="28"> Bump.sh: Universal API

Create, preview, validate, and manage API documentation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bumpsh/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bump.sh
- **Vendor API docs:** https://developers.bump.sh/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Hubs](actions/list-hubs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bumpsh/actions/list-hubs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Branch](actions/create-branch.md) | create | Creates a new branch in Bump.sh. |
| [Delete Branch](actions/delete-branch.md) | delete | Deletes an existing branch from Bump.sh. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from a Bump.sh documentation. |
| [Set Default Branch](actions/set-default-branch.md) | update | Sets the default branch for a Bump.sh documentation. |

### Diff

| Action | Operation | Description |
| --- | --- | --- |
| [Create Diff](actions/create-diff.md) | create | Creates a diff in Bump.sh. |
| [Get Diff](actions/get-diff.md) | read | Retrieves a diff from Bump.sh. |

### Hub

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hub](actions/get-hub.md) | read | Retrieves a hub from Bump.sh. |
| [List Hubs](actions/list-hubs.md) | read | Retrieves hubs from Bump.sh. |

### Mcpserverdocument

| Action | Operation | Description |
| --- | --- | --- |
| [Deploy MCP Server Document](actions/deploy-mcp-server-document.md) | create |  |

### Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preview](actions/create-preview.md) | create | Creates a preview in Bump.sh. |
| [Update Preview](actions/update-preview.md) | update | Updates an existing preview in Bump.sh. |

### Statuscheck

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Checks the Bump.sh API status. |

### Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Definition](actions/validate-definition.md) | create | Validates a documentation definition in Bump.sh. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Version](actions/create-version.md) | create | Creates a new documentation version in Bump.sh. |
| [Get Version](actions/get-version.md) | read | Retrieves a documentation version from Bump.sh. |

