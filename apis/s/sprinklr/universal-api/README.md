# <img src="https://images.mindcloud.co/apps/icons/sprinklr_1775829489069.png" alt="Sprinklr logo" width="28" height="28"> Sprinklr: Universal API

Sprinklr is an AI-native customer experience platform. This wrapper provides OAuth-authenticated access to Sprinklr API 2.0 resources including search, standard entities, custom entities, accounts, tasks, cases, profiles, messages, and comments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sprinklr/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sprinklr.com/
- **Vendor API docs:** https://dev.sprinklr.com/api2-0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Custom Entity Definitions](actions/list-custom-entity-definitions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Sprinklr. |

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Case](actions/create-case.md) | create | Creates a case in Sprinklr. |
| [Get Case](actions/get-case.md) | read | Retrieves a case from Sprinklr. |
| [Update Case](actions/update-case.md) | update | Updates an existing case in Sprinklr. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a comment in Sprinklr. |

### Custom Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Entity](actions/create-custom-entity.md) | create | Creates a custom entity in Sprinklr. |
| [Delete Custom Entity](actions/delete-custom-entity.md) | delete | Deletes an existing custom entity from Sprinklr. |
| [Get Custom Entity](actions/get-custom-entity.md) | read | Retrieves a custom entity from Sprinklr. |
| [Patch Custom Entity](actions/patch-custom-entity.md) | update | Updates part of a custom entity in Sprinklr. |
| [Update Custom Entity](actions/update-custom-entity.md) | update | Updates an existing custom entity in Sprinklr. |
| [Upsert Custom Entity](actions/upsert-custom-entity.md) | update | Updates or creates a custom entity in Sprinklr. |

### Custom Entity Definition

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Entity Definitions](actions/list-custom-entity-definitions.md) | read | Retrieves custom entity definitions from Sprinklr. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Standard Entity Field](actions/get-standard-entity-field.md) | read | Retrieves a standard entity field from Sprinklr. |
| [List Custom Entity Fields](actions/list-custom-entity-fields.md) | read | Retrieves custom entity fields from Sprinklr. |
| [List Standard Entity Fields](actions/list-standard-entity-fields.md) | read | Retrieves standard entity fields from Sprinklr. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Sprinklr. |
| [List Case Messages](actions/list-case-messages.md) | read | Retrieves case messages from Sprinklr. |
| [Perform Message Action](actions/perform-message-action.md) | update | Updates a message in Sprinklr by performing an action. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Participant](actions/create-participant.md) | create | Creates a participant in Sprinklr. |
| [Get Participant](actions/get-participant.md) | read | Retrieves a participant from Sprinklr. |
| [List Account Participants](actions/list-account-participants.md) | read | Retrieves account participants from Sprinklr. |
| [Update Account Participant](actions/update-account-participant.md) | update | Updates an existing account participant in Sprinklr. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Results Page](actions/get-search-results-page.md) | read | Retrieves a search results page from Sprinklr. |
| [Search Entities](actions/search-entities.md) | read | Finds entities in Sprinklr by search criteria. |

### Standard Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Standard Entity](actions/create-standard-entity.md) | create | Creates a standard entity in Sprinklr. |
| [Delete Standard Entity](actions/delete-standard-entity.md) | delete | Deletes an existing standard entity from Sprinklr. |
| [Get Standard Entity](actions/get-standard-entity.md) | read | Retrieves a standard entity from Sprinklr. |
| [Get Standard Entity By Primary Key](actions/get-standard-entity-by-primary-key.md) | read | Retrieves a standard entity from Sprinklr by primary key. |
| [Patch Standard Entity](actions/patch-standard-entity.md) | update | Updates part of a standard entity in Sprinklr. |
| [Search Standard Entities By Primary Key Prefix](actions/search-standard-entities-by-primary-key-prefix.md) | read | Finds standard entities in Sprinklr by primary key prefix. |
| [Update Standard Entity](actions/update-standard-entity.md) | update | Updates an existing standard entity in Sprinklr. |
| [Upsert Standard Entity](actions/upsert-standard-entity.md) | update | Updates or creates a standard entity in Sprinklr. |
| [Upsert Standard Entity By Primary Key](actions/upsert-standard-entity-by-primary-key.md) | update | Updates or creates a standard entity in Sprinklr by primary key. |

### Standard Entity Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Standard Entity Definition](actions/get-standard-entity-definition.md) | read | Retrieves a standard entity definition from Sprinklr. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Sprinklr. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Sprinklr. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Sprinklr. |
| [Get Tasks](actions/get-tasks.md) | read | Retrieves tasks from Sprinklr. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Sprinklr. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Search Profiles](actions/search-profiles.md) | read | Finds profiles in Sprinklr by search criteria. |

