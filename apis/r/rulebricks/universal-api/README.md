# <img src="https://images.mindcloud.co/apps/icons/rulebricks_1775149454011.png" alt="Rulebricks logo" width="28" height="28"> Rulebricks: Universal API

Decision automation platform for visual rules, flows, and embedded API-driven workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rulebricks/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rulebricks.com/
- **Vendor API docs:** https://rulebricks.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rulebricks/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Context

| Action | Operation | Description |
| --- | --- | --- |
| [Create Context](actions/create-context.md) | create | Creates a new context in Rulebricks. |
| [Delete Context](actions/delete-context.md) | delete | Deletes a context from Rulebricks. |
| [Get Context](actions/get-context.md) | read | Retrieves a context from Rulebricks. |
| [List Contexts](actions/list-contexts.md) | read | Retrieves contexts from Rulebricks. |
| [Update Context](actions/update-context.md) | update | Updates an existing context in Rulebricks. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Folder](actions/create-or-update-folder.md) | create | Creates or updates a rule folder in Rulebricks. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a rule folder from Rulebricks. |
| [List Folders](actions/list-folders.md) | read | Retrieves rule folders from Rulebricks. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Rule](actions/delete-rule.md) | delete | Deletes a rule from Rulebricks. |
| [Export Rule](actions/export-rule.md) | read | Exports a rule from Rulebricks. |
| [Import Rule](actions/import-rule.md) | create | Creates or updates a rule in Rulebricks. |
| [List Rules](actions/list-rules.md) | read | Retrieves rules from Rulebricks. |

### Rule Result

| Action | Operation | Description |
| --- | --- | --- |
| [Solve Rule](actions/solve-rule.md) | read | Executes a rule in Rulebricks. |

### Rule Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rule Test](actions/create-rule-test.md) | create | Creates a test for a Rulebricks rule. |
| [Delete Rule Test](actions/delete-rule-test.md) | delete | Deletes a test from a Rulebricks rule. |
| [List Rule Tests](actions/list-rule-tests.md) | read | Retrieves tests for a Rulebricks rule. |

### Value

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Dynamic Value](actions/delete-dynamic-value.md) | delete | Deletes a dynamic value from Rulebricks. |
| [List Dynamic Values](actions/list-dynamic-values.md) | read | Retrieves dynamic values from Rulebricks. |
| [Update or Add Dynamic Values](actions/update-or-add-dynamic-values.md) | update | Updates or adds dynamic values in Rulebricks. |

