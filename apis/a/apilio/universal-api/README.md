# <img src="https://images.mindcloud.co/apps/icons/apilio_1776269911634.png" alt="Apilio logo" width="28" height="28"> Apilio: Universal API

Apilio is a smart-home logic platform with a REST API for variables, conditions, and logicblocks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apilio/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.apilio.com
- **Vendor API docs:** https://documenter.getpostman.com/view/13480928/TzCHAVD2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Boolean Variables](actions/list-boolean-variables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apilio/actions/list-boolean-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Boolean Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Boolean Variable](actions/get-boolean-variable.md) | read |  |
| [List Boolean Variables](actions/list-boolean-variables.md) | read |  |
| [Update Boolean Variable](actions/update-boolean-variable.md) | update |  |

### Condition

| Action | Operation | Description |
| --- | --- | --- |
| [List Conditions](actions/list-conditions.md) | read |  |

### Logicblock

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate Logicblock](actions/evaluate-logicblock.md) | update |  |
| [List Logicblocks](actions/list-logicblocks.md) | read |  |
| [Set Logicblock Active State](actions/set-logicblock-active-state.md) | update |  |

### Numeric Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Numeric Variable](actions/get-numeric-variable.md) | read |  |
| [List Numeric Variables](actions/list-numeric-variables.md) | read |  |
| [Update Numeric Variable](actions/update-numeric-variable.md) | update |  |

### String Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get String Variable](actions/get-string-variable.md) | read |  |
| [List String Variables](actions/list-string-variables.md) | read |  |
| [Update String Variable](actions/update-string-variable.md) | update |  |

### Time Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Condition](actions/get-time-condition.md) | read |  |
| [List Time Conditions](actions/list-time-conditions.md) | read |  |

### Tuya Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tuya Condition](actions/get-tuya-condition.md) | read |  |
| [List Tuya Conditions](actions/list-tuya-conditions.md) | read |  |

### Variable Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variable Condition](actions/get-variable-condition.md) | read |  |
| [List Variable Conditions](actions/list-variable-conditions.md) | read |  |

