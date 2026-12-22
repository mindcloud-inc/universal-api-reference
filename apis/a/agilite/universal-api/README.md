# Agilite: Universal API

Agilit-e centralizes business logic and processes as API-accessible microservices, including keywords, BPM workflows, roles, templates, connectors, data mapping, numbering, files, and utility services.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agilite/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agilite.io
- **Vendor API docs:** https://docs.agilite.io/docs/api-server-fundamentals

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Active BPM Steps](actions/get-active-bpm-steps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-active-bpm-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processKey": "string"
  }
}'
```

## Actions (24)

### Active Bpm Step

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active BPM Steps](actions/get-active-bpm-steps.md) | read | Retrieves active BPM steps from Agilite by process key. |

### Active Bpm User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active BPM Users](actions/get-active-bpm-users.md) | read | Retrieves active BPM users from Agilite by process key. |

### Assigned Bpm Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assigned BPM Roles](actions/get-assigned-bpm-roles.md) | read | Retrieves assigned BPM roles from Agilite for a BPM record. |

### Bpm Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get BPM Profile By Key](actions/get-bpm-profile-by-key.md) | read | Retrieves BPM profiles from Agilite by profile key. |

### Bpm Record

| Action | Operation | Description |
| --- | --- | --- |
| [Register BPM Record](actions/register-bpm-record.md) | create | Registers a new BPM record in Agilite. |

### Bpm Record State

| Action | Operation | Description |
| --- | --- | --- |
| [Get BPM Record State](actions/get-bpm-record-state.md) | read | Retrieves a BPM record state from Agilite. |

### Bpm Role Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign BPM Role](actions/assign-bpm-role.md) | update | Assigns a role to a BPM record in Agilite. |

### Bpm Step Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute BPM Step](actions/execute-bpm-step.md) | update | Executes a BPM record in Agilite. |

### Connector Result

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Connector Route](actions/execute-connector-route.md) | create | Executes a connector route in Agilite by profile and route key. |

### Data Mapping Result

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Data Mapping](actions/execute-data-mapping.md) | create | Executes a data mapping profile in Agilite by profile key. |

### Generated Number

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Number](actions/generate-number.md) | create | Generates a unique number in Agilite by profile key. |

### Keyword Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Label By Value](actions/get-keyword-label-by-value.md) | read | Retrieves a keyword label from Agilite by profile and value key. |

### Keyword Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Keyword Profiles](actions/list-keyword-profiles.md) | read | Retrieves all keyword profiles from Agilite. |

### Keyword Profile Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Profile Keys By Group](actions/get-keyword-profile-keys-by-group.md) | read | Retrieves keyword profile keys from Agilite by group. |

### Keyword Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Value By Label](actions/get-keyword-value-by-label.md) | read | Retrieves a keyword value from Agilite by profile and label key. |
| [Get Keyword Values By Profile Key](actions/get-keyword-values-by-profile-key.md) | read | Retrieves keyword values from Agilite by profile key. |

### Numbering Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Numbering Profiles](actions/list-numbering-profiles.md) | read | Retrieves all numbering profiles from Agilite. |

### Responsible Bpm Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Responsible BPM Roles](actions/get-responsible-bpm-roles.md) | read | Retrieves responsible BPM roles from Agilite for a BPM stub. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role](actions/get-role.md) | read | Retrieves responsible users from Agilite by role and conditional level. |

### Template Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Template Profiles](actions/list-template-profiles.md) | read | Retrieves all template profiles from Agilite. |

### Template Result

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Template](actions/execute-template.md) | create | Executes a template in Agilite by profile key. |

### Tier Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tier Structure By Key](actions/get-tier-structure-by-key.md) | read | Retrieves tier structure profiles from Agilite by tier keys. |
| [List Tier Structures](actions/list-tier-structures.md) | read | Retrieves all tier structure profiles from Agilite. |

### Uuid

| Action | Operation | Description |
| --- | --- | --- |
| [Generate UUID](actions/generate-uuid.md) | create | Generates a new UUID in Agilite. |

