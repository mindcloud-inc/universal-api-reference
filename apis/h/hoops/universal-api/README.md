# <img src="https://images.mindcloud.co/apps/icons/hoops_1776695983700.png" alt="Hoops logo" width="28" height="28"> Hoops: Universal API

Manage governed infrastructure access, sessions, and service accounts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hoops/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hoop.dev
- **Vendor API docs:** https://docs.hoop.dev/beta-docs/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoops/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Agent Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent Key](actions/create-agent-key.md) | create |  |
| [Delete Agent Key](actions/delete-agent-key.md) | delete |  |
| [List Agent Keys](actions/list-agent-keys.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create |  |
| [Delete Connection](actions/delete-connection.md) | delete |  |
| [Get Connection](actions/get-connection.md) | read |  |
| [List Connections](actions/list-connections.md) | read |  |
| [Test Connection](actions/test-connection.md) | read |  |
| [Update Connection](actions/update-connection.md) | update |  |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review](actions/get-review.md) | read |  |
| [List Reviews](actions/list-reviews.md) | read |  |
| [Update Review Status](actions/update-review-status.md) | update |  |

### Runbook

| Action | Operation | Description |
| --- | --- | --- |
| [List Runbooks](actions/list-runbooks.md) | read |  |
| [Runbook Exec](actions/runbook-exec.md) | create |  |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read |  |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Account](actions/create-service-account.md) | create |  |
| [List Service Accounts](actions/list-service-accounts.md) | read |  |
| [Update Service Account](actions/update-service-account.md) | update |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [Get Session](actions/get-session.md) | read |  |
| [Kill Session](actions/kill-session.md) | delete |  |
| [List Sessions](actions/list-sessions.md) | read |  |
| [Reviewed Exec](actions/reviewed-exec.md) | update |  |
| [Update Session Metadata](actions/update-session-metadata.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User Info](actions/get-user-info.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

