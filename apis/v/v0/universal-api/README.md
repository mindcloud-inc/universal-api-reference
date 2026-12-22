# <img src="https://images.mindcloud.co/apps/icons/v0_1774285054956.png" alt="v0 logo" width="28" height="28"> v0: Universal API

Build, manage, and deploy AI-generated web apps with v0

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/v0/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://v0.dev
- **Vendor API docs:** https://v0.app/docs/api/platform/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/v0/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing](actions/get-billing.md) | read | Retrieves billing details for the current user in v0. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in v0. |
| [Find Chats](actions/find-chats.md) | read | Finds chats in the v0 workspace. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from v0 by ID. |
| [Initialize Chat](actions/initialize-chat.md) | create | Initializes a new chat in v0 from source content. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in v0. |

### Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deployment](actions/create-deployment.md) | create | Creates a new deployment in v0. |
| [Find Deployments](actions/find-deployments.md) | read | Finds deployments in the v0 workspace. |

### Deployment Log

| Action | Operation | Description |
| --- | --- | --- |
| [Find Deployment Logs](actions/find-deployment-logs.md) | read | Finds logs for a v0 deployment. |

### Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment Variables](actions/create-environment-variables.md) | create | Creates project environment variables in v0. |
| [Find Environment Variables](actions/find-environment-variables.md) | read | Finds project environment variables in v0. |
| [Update Environment Variables](actions/update-environment-variables.md) | update | Updates project environment variables in v0. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Find Chat Messages](actions/find-chat-messages.md) | read | Finds messages in a v0 chat. |
| [Send Message](actions/send-message.md) | create | Sends a message to an existing v0 chat. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves the current plan from v0. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in v0. |
| [Find Projects](actions/find-projects.md) | read | Finds projects in the v0 workspace. |
| [Get Project by ID](actions/get-project-by-id.md) | read | Retrieves a project from v0 by ID. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in v0. |

### Rate Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Find Rate Limit](actions/find-rate-limit.md) | read | Retrieves rate limit details from v0. |

### Scope

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Scopes](actions/get-user-scopes.md) | read | Retrieves the current user scopes from v0. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from v0. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Find Chat Versions](actions/find-chat-versions.md) | read | Finds versions for a v0 chat. |
| [Get Chat Version](actions/get-chat-version.md) | read | Retrieves a chat version from v0 by ID. |

