# <img src="https://images.mindcloud.co/apps/icons/favicon-1_1774975638270.png" alt="Inistate logo" width="28" height="28"> Inistate: Universal API

Manage Inistate modules, entries, and workflow activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/inistate/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://inistate.com/
- **Vendor API docs:** https://app.swaggerhub.com/apis-docs/Inistate/InistateAPI/1.0.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace](actions/get-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Stage0 Activity Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stage0 Create Form](actions/get-stage0-create-form.md) | read | Retrieves the Stage0 create form from Inistate. |
| [Get Stage0 Edit Form](actions/get-stage0-edit-form.md) | read | Retrieves the Stage0 edit form from Inistate. |
| [Get Stage0 Quick View Form](actions/get-stage0-quick-view-form.md) | read | Retrieves the Stage0 quick-view form from Inistate. |
| [Get Stage0 View Form](actions/get-stage0-view-form.md) | read | Retrieves the Stage0 view form from Inistate. |

### Stage0 Activity Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Stage0 Activity](actions/run-stage0-activity.md) | update | Performs a Stage0 activity on an entry in Inistate. |

### Stage0 Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stage0 Entry](actions/create-stage0-entry.md) | create | Creates a new Stage0 entry in Inistate. |
| [Delete Stage0 Entry](actions/delete-stage0-entry.md) | delete | Deletes an existing Stage0 entry from Inistate. |
| [Duplicate Stage0 Entry](actions/duplicate-stage0-entry.md) | create | Creates a duplicated Stage0 entry in Inistate. |
| [Update Stage0 Entry](actions/update-stage0-entry.md) | update | Updates an existing Stage0 entry in Inistate. |

### Stage0 Entry Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Stage0 Entries](actions/list-stage0-entries.md) | read | Retrieves Stage0 entries from Inistate. |

### Stage0 Listing Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stage0 Listing Metadata](actions/get-stage0-listing-metadata.md) | read | Retrieves Stage0 listing metadata from Inistate. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Inistate. |
| [List Workspaces](actions/list-workspaces.md) | read | Finds workspaces in Inistate by name. |

