# <img src="https://images.mindcloud.co/apps/icons/elmah-icon_1775666800603.png" alt="elmah.io logo" width="28" height="28"> elmah.io: Universal API

Monitor errors, logs, deployments, heartbeats, and uptime checks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/elmahio/latest
- **Category:** IT Operations / Observability
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://elmah.io
- **Vendor API docs:** https://docs.elmah.io/using-the-rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Logs](actions/list-logs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/list-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Log](actions/create-log.md) | create | Creates a new log in elmah.io. |
| [Delete Log](actions/delete-log.md) | delete | Deletes an existing log from elmah.io. |
| [Diagnose Log](actions/diagnose-log.md) | read | Retrieves log diagnostics from elmah.io. |
| [Disable Log](actions/disable-log.md) | update | Disables a log in elmah.io. |
| [Enable Log](actions/enable-log.md) | update | Enables a log in elmah.io. |
| [Get Log](actions/get-log.md) | read | Retrieves a log from elmah.io. |
| [List Logs](actions/list-logs.md) | read | Retrieves logs from elmah.io. |

### Deployments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deployment](actions/create-deployment.md) | create | Creates a new deployment in elmah.io. |
| [Delete Deployment](actions/delete-deployment.md) | delete | Deletes an existing deployment from elmah.io. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment from elmah.io. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves deployments from elmah.io. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in elmah.io. |
| [Create Messages Bulk](actions/create-messages-bulk.md) | create | Creates one or more messages in elmah.io. |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from elmah.io. |
| [Delete Messages](actions/delete-messages.md) | delete | Deletes messages from a log in elmah.io. |
| [Fix Message](actions/fix-message.md) | update | Marks a message as fixed in elmah.io. |
| [Fix Messages](actions/fix-messages.md) | update | Marks messages as fixed in elmah.io. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from elmah.io. |
| [Hide Message](actions/hide-message.md) | update | Hides a message in elmah.io. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from a log in elmah.io. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Heartbeat](actions/create-heartbeat.md) | create | Creates a new heartbeat in elmah.io. |

