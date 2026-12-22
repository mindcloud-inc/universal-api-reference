# <img src="https://images.mindcloud.co/apps/icons/a-itableai_1778076638646.png" alt="AITable.ai logo" width="28" height="28"> AITable.ai: Universal API

AITable.ai is a spreadsheet-database platform for managing spaces, datasheets, records, fields, views, files, teams, and roles through the AITable Fusion API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aITableai/latest
- **Category:** IT Operations / Database
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://aitable.ai
- **Vendor API docs:** https://developers.aitable.ai/api/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Member](actions/get-member.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "unitId": "string"
  }
}'
```

## Actions (22)

### Datasheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Datasheet](actions/create-datasheet.md) | create | Creates a new datasheet in AITable.ai. |

### Embedded Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embedded Link](actions/create-embedded-link.md) | create | Creates a new embedded link in AITable.ai. |
| [Delete Embedded Link](actions/delete-embedded-link.md) | delete | Deletes an existing embedded link from AITable.ai. |
| [List Embedded Links](actions/list-embedded-links.md) | read | Retrieves embedded links for a node in AITable.ai. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new datasheet field in AITable.ai. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing datasheet field from AITable.ai. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from a datasheet in AITable.ai. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member from a space in AITable.ai. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves members of a team in AITable.ai. |

### Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node](actions/get-node.md) | read | Retrieves a node from a space in AITable.ai. |
| [List Nodes](actions/list-nodes.md) | read | Retrieves nodes from a space in AITable.ai. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Records](actions/create-records.md) | create | Creates new records in a datasheet in AITable.ai. |
| [Delete Records](actions/delete-records.md) | delete | Deletes existing records from a datasheet in AITable.ai. |
| [List Records](actions/list-records.md) | read | Retrieves records from a datasheet in AITable.ai. |
| [Update Records](actions/update-records.md) | update | Updates existing records in a datasheet in AITable.ai. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from a space in AITable.ai. |

### Role Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Role Units](actions/list-role-units.md) | read | Retrieves units under a role in AITable.ai. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read | Retrieves a list of spaces from AITable.ai. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in AITable.ai. |
| [List Sub Teams](actions/list-sub-teams.md) | read | Retrieves sub teams from AITable.ai. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in AITable.ai. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves views from a datasheet in AITable.ai. |

