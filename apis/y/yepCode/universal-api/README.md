# <img src="https://images.mindcloud.co/apps/icons/yep-code_1774981398245.png" alt="YepCode logo" width="28" height="28"> YepCode: Universal API

Build, run, and manage integration processes and automation code

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yepCode/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://yepcode.io
- **Vendor API docs:** https://cloud.yepcode.io/api/rest/public/swagger-ui/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get processes](actions/get-processes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-processes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (37)

### Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Get execution](actions/get-execution.md) | read | Retrieves details for an execution from YepCode. |
| [Get executions](actions/get-executions.md) | read | Retrieves a list of executions from YepCode. |
| [Kill execution](actions/kill-execution.md) | update | Updates an execution in YepCode by terminating it. |
| [Rerun execution](actions/rerun-execution.md) | create | Creates a new execution in YepCode from an existing one. |

### Execution Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get execution logs](actions/get-execution-logs.md) | read | Retrieves execution log entries from YepCode. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [Create module](actions/create-module.md) | create | Creates a new module in YepCode. |
| [Create module version alias](actions/create-module-version-alias.md) | create | Creates a module version alias in YepCode. |
| [Delete module](actions/delete-module.md) | delete | Deletes an existing module from YepCode. |
| [Get module](actions/get-module.md) | read | Retrieves details for a module from YepCode. |
| [Get modules](actions/get-modules.md) | read | Retrieves a list of modules from YepCode. |
| [Publish module version](actions/publish-module-version.md) | create | Creates a published module version in YepCode. |

### Module Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get module versions](actions/get-module-versions.md) | read | Retrieves module version records from YepCode. |

### Module Version Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Get module version alias](actions/get-module-version-alias.md) | read | Retrieves a module version alias from YepCode. |
| [Get module version aliases](actions/get-module-version-aliases.md) | read | Retrieves module version aliases from YepCode. |

### Object

| Action | Operation | Description |
| --- | --- | --- |
| [Get storage object helper](actions/get-storage-object-helper.md) | read | Retrieves a storage object from YepCode. |
| [Upload storage object](actions/upload-storage-object.md) | create | Creates a storage object in YepCode from a file. |
| [Upload storage object raw](actions/upload-storage-object-raw.md) | create | Creates a storage object in YepCode from raw content. |

### Process

| Action | Operation | Description |
| --- | --- | --- |
| [Create process](actions/create-process.md) | create | Creates a new process in YepCode. |
| [Create process version alias](actions/create-process-version-alias.md) | create | Creates a process version alias in YepCode. |
| [Delete process](actions/delete-process.md) | delete | Deletes an existing process from YepCode. |
| [Execute process async](actions/execute-process-async.md) | create | Creates an asynchronous process execution in YepCode. |
| [Get process](actions/get-process.md) | read | Retrieves details for a process from YepCode. |
| [Get processes](actions/get-processes.md) | read | Retrieves a list of processes from YepCode. |
| [Publish process version](actions/publish-process-version.md) | create | Creates a published process version in YepCode. |
| [Schedule process](actions/schedule-process.md) | create | Creates a scheduled process in YepCode. |

### Process Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get process versions](actions/get-process-versions.md) | read | Retrieves process version records from YepCode. |

### Process Version Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Get process version alias](actions/get-process-version-alias.md) | read | Retrieves a process version alias from YepCode. |
| [Get process version aliases](actions/get-process-version-aliases.md) | read | Retrieves process version aliases from YepCode. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get scheduled process](actions/get-schedule.md) | read | Retrieves a scheduled process from YepCode. |
| [Get scheduled processes](actions/get-schedules.md) | read | Retrieves a list of scheduled processes from YepCode. |
| [Pause scheduled process](actions/pause-schedule.md) | update | Updates a scheduled process in YepCode by pausing it. |
| [Resume scheduled process](actions/resume-schedule.md) | update | Updates a scheduled process in YepCode by resuming it. |

### Storage Object

| Action | Operation | Description |
| --- | --- | --- |
| [Get storage objects](actions/get-storage-objects.md) | read | Retrieves storage object records from YepCode. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create variable](actions/create-variable.md) | create | Creates a new variable in YepCode. |
| [Delete variable](actions/delete-variable.md) | delete | Deletes an existing variable from YepCode. |
| [Get variables](actions/get-variables.md) | read | Retrieves a list of variables from YepCode. |
| [Update variable](actions/update-variable.md) | update | Updates an existing variable in YepCode. |

