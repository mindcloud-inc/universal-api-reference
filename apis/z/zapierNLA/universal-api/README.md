# <img src="https://images.mindcloud.co/apps/icons/zapier-nla-icon_1776707348057.png" alt="Zapier NLA logo" width="28" height="28"> Zapier NLA: Universal API

Zapier NLA exposes Zapier AI Actions so users can search available automations, configure exposed actions, inspect exposed actions, and retrieve execution details through Zapier's natural-language action API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zapierNLA/latest
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nla.zapier.com/
- **Vendor API docs:** https://nla.zapier.com/api/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Connection](actions/check-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/check-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Directory Actions](actions/list-directory-actions.md) | read |  |

### Configuration Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Configuration Link](actions/get-configuration-link.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Check Connection](actions/check-connection.md) | read |  |

### Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Dynamic Exposed Action](actions/execute-dynamic-exposed-action.md) | create |  |
| [Execute Exposed Action](actions/execute-exposed-action.md) | create |  |

### Execution Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Execution Log](actions/get-execution-log.md) | read |  |

### Exposed Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Exposed Actions](actions/list-exposed-actions.md) | read |  |

### Guided Recipe

| Action | Operation | Description |
| --- | --- | --- |
| [List Guided Recipes](actions/list-guided-recipes.md) | read |  |

