# <img src="https://images.mindcloud.co/apps/icons/q-stash_1776783252436.png" alt="QStash logo" width="28" height="28"> QStash: Universal API

QStash is Upstash's HTTP-based message queue and scheduler for reliably publishing, enqueueing, scheduling, and inspecting webhook deliveries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qStash/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://upstash.com/qstash
- **Vendor API docs:** https://upstash.com/docs/qstash/overall/getstarted

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Schedules](actions/list-schedules.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qStash/actions/list-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get URL Group](actions/get-url-group.md) | read | Retrieves a URL Group from QStash by name. |
| [List URL Groups](actions/list-url-groups.md) | read | Retrieves all URL Groups from QStash. |
| [Remove URL Group](actions/remove-url-group.md) | delete | Deletes a URL Group from QStash. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Cancel Messages](actions/bulk-cancel-messages.md) | delete | Cancels multiple messages in QStash by ID. |
| [Cancel Message](actions/cancel-message.md) | delete | Cancels a queued or scheduled message in QStash. |
| [Enqueue Message](actions/enqueue-message.md) | create | Enqueues a message in a QStash queue. |
| [Get DLQ Message](actions/get-dlq-message.md) | read | Retrieves a dead-letter queue message from QStash. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from QStash by ID. |
| [List DLQ Messages](actions/list-dlq-messages.md) | read | Retrieves all dead-letter queue messages from QStash. |
| [Publish Message](actions/publish-message.md) | create | Publishes a message to a QStash destination. |

### Queues

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Queue](actions/delete-queue.md) | delete | Deletes an existing queue from QStash. |
| [Get Queue](actions/get-queue.md) | read | Retrieves a queue from QStash by name. |
| [Pause Queue](actions/pause-queue.md) | update | Pauses an existing queue in QStash. |
| [Resume Queue](actions/resume-queue.md) | update | Resumes a paused queue in QStash. |
| [Upsert Queue](actions/upsert-queue.md) | create | Creates a QStash queue, or updates one if it exists. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a recurring delivery schedule in QStash. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes an existing schedule from QStash. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves a schedule from QStash by ID. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves all existing schedules from QStash. |
| [Pause Schedule](actions/pause-schedule.md) | update | Pauses an existing schedule in QStash. |
| [Resume Schedule](actions/resume-schedule.md) | update | Resumes a paused schedule in QStash. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signing Keys](actions/get-signing-keys.md) | read | Retrieves the current signing keys from QStash. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Add URL Group Endpoints](actions/add-url-group-endpoints.md) | create | Adds endpoints to a QStash URL Group, creating it if needed. |
| [Remove URL Group Endpoints](actions/remove-url-group-endpoints.md) | delete | Removes endpoints from a QStash URL Group. |

