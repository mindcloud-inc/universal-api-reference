# <img src="https://images.mindcloud.co/apps/icons/ui-path-orchestrator_1778005544364.png" alt="UiPath Orchestrator logo" width="28" height="28"> UiPath Orchestrator: Universal API

UiPath Orchestrator manages automation folders, assets, queues, jobs, robots, machines, tasks, processes, schedules, and related operational resources through UiPath Automation Cloud APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uiPathOrchestrator/latest
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.uipath.com/product/orchestrator
- **Vendor API docs:** https://docs.uipath.com/orchestrator/automation-cloud/latest/api-guide/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get asset](actions/get-asset.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uiPathOrchestrator/actions/get-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (30)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Create asset](actions/create-asset.md) | create |  |
| [Delete asset](actions/delete-asset.md) | delete |  |
| [Get asset](actions/get-asset.md) | read |  |
| [List assets](actions/list-assets.md) | read |  |
| [Update asset](actions/update-asset.md) | update |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get folder](actions/get-folder.md) | read |  |
| [List folders](actions/list-folders.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get job](actions/get-job.md) | read |  |
| [List jobs](actions/list-jobs.md) | read |  |
| [Start jobs](actions/start-jobs.md) | create |  |
| [Stop job](actions/stop-job.md) | update |  |

### Machine

| Action | Operation | Description |
| --- | --- | --- |
| [Get machine](actions/get-machine.md) | read |  |
| [List machines](actions/list-machines.md) | read |  |

### Process

| Action | Operation | Description |
| --- | --- | --- |
| [Get process](actions/get-process.md) | read |  |
| [List processes](actions/list-processes.md) | read |  |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Create queue](actions/create-queue.md) | create |  |
| [Get queue](actions/get-queue.md) | read |  |
| [List queues](actions/list-queues.md) | read |  |

### Queue Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get queue item](actions/get-queue-item.md) | read |  |
| [List queue items](actions/list-queue-items.md) | read |  |

### Robot

| Action | Operation | Description |
| --- | --- | --- |
| [Get robot](actions/get-robot.md) | read |  |
| [List robots](actions/list-robots.md) | read |  |

### Runtime License

| Action | Operation | Description |
| --- | --- | --- |
| [List runtime licenses](actions/list-runtime-licenses.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get schedule](actions/get-schedule.md) | read |  |
| [List schedules](actions/list-schedules.md) | read |  |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [List settings](actions/list-settings.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get task](actions/get-task.md) | read |  |
| [List tasks across folders](actions/list-tasks-across-folders.md) | read |  |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [List tenants](actions/list-tenants.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List users](actions/list-users.md) | read |  |

