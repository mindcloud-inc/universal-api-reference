# <img src="https://images.mindcloud.co/apps/icons/wodely_1774628408923.png" alt="Wodely logo" width="28" height="28"> Wodely: Universal API

Manage last-mile delivery operations and commerce order integrations with Wodely

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wodely/latest
- **Category:** Commerce
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wodely.com/
- **Vendor API docs:** https://app.wodely.com/doc/api-documentation.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Drivers](actions/list-drivers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/list-drivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Ping API](actions/ping-api.md) | read |  |

### Driver

| Action | Operation | Description |
| --- | --- | --- |
| [List Drivers](actions/list-drivers.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create GloriaFood Job](actions/create-gloriafood-job.md) | create |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create CloudWaitress Order](actions/create-cloudwaitress-order.md) | create |  |
| [Create Yelo Order](actions/create-yelo-order.md) | create |  |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Search Routes](actions/search-routes.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Tasks to Driver in Batch](actions/assign-tasks-to-driver-in-batch.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Create Tasks in Batch](actions/create-tasks-in-batch.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [Search Tasks](actions/search-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |
| [Update Task Status in Batch](actions/update-task-status-in-batch.md) | update |  |
| [Update Tasks in Batch](actions/update-tasks-in-batch.md) | update |  |

### Taskfile

| Action | Operation | Description |
| --- | --- | --- |
| [List Task POD/POC Files](actions/list-task-podpoc-files.md) | read |  |

### Taskpackage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Packages in Batch](actions/create-task-packages-in-batch.md) | create |  |
| [Delete Task Package](actions/delete-task-package.md) | delete |  |
| [Get Task Package](actions/get-task-package.md) | read |  |
| [Search Task Packages](actions/search-task-packages.md) | read |  |
| [Update Task Package](actions/update-task-package.md) | update |  |

