# <img src="https://images.mindcloud.co/apps/icons/castor_1776717956781.png" alt="Castor EDC logo" width="28" height="28"> Castor EDC: Universal API

Access Castor EDC studies, users, participants, records, forms, and clinical data through the official Castor EDC API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/castorEDC/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.castoredc.com/
- **Vendor API docs:** https://us.castoredc.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castorEDC/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Export Study Data](actions/export-study-data.md) | read | Exports study data from Castor EDC as a dataset. |
| [Export Study Structure](actions/export-study-structure.md) | read | Exports study structure from Castor EDC as a dataset. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field](actions/get-field.md) | read | Retrieves a field from Castor EDC by ID. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from a study in Castor EDC. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Export](actions/download-export.md) | read | Downloads an export file from Castor EDC. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Castor EDC by ID. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from a study in Castor EDC. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Study User](actions/add-study-user.md) | create | Adds a user to a study in Castor EDC. |
| [Create Participant](actions/create-participant.md) | create | Creates a participant in Castor EDC. |
| [Create Record](actions/create-record.md) | create | Creates a record in Castor EDC. |
| [Get Participant](actions/get-participant.md) | read | Retrieves a participant from Castor EDC by ID. |
| [Get Query](actions/get-query.md) | read | Retrieves a query from Castor EDC by ID. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from Castor EDC by ID. |
| [Get Study](actions/get-study.md) | read | Retrieves a study from Castor EDC by ID. |
| [Get Study Statistics](actions/get-study-statistics.md) | read | Retrieves study statistics from Castor EDC by study ID. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Castor EDC by ID. |
| [List Export Jobs](actions/list-export-jobs.md) | read | Retrieves export jobs from Castor EDC by study. |
| [List Participants](actions/list-participants.md) | read | Retrieves study participants from Castor EDC. |
| [List Records](actions/list-records.md) | read | Retrieves study records from Castor EDC. |
| [List Studies](actions/list-studies.md) | read | Retrieves studies the current Castor EDC user can access. |
| [List Study Users](actions/list-study-users.md) | read | Retrieves study users from Castor EDC by study ID. |
| [Request Multi Export](actions/request-multi-export.md) | create | Requests multiple study exports in Castor EDC. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [List Queries](actions/list-queries.md) | read | Retrieves study queries from Castor EDC. |

### Repeating Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Repeating Data Definitions](actions/list-repeating-data-definitions.md) | read | Retrieves repeating data definitions from Castor EDC. |

### Repeating Data Instance

| Action | Operation | Description |
| --- | --- | --- |
| [List Participant Repeating Data Instances](actions/list-participant-repeating-data-instances.md) | read | Retrieves repeating data instances for a participant in Castor EDC. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from a study in Castor EDC. |

### Study Data Point

| Action | Operation | Description |
| --- | --- | --- |
| [Get Participant Study Data Collection](actions/get-participant-study-data-collection.md) | read | Retrieves study data for a participant in Castor EDC. |
| [Upsert Participant Study Data Collection](actions/upsert-participant-study-data-collection.md) | update | Updates participant study data in Castor EDC. |

### Study User

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Study User](actions/remove-study-user.md) | delete | Deletes a study user from Castor EDC. |
| [Replace Study User Roles](actions/replace-study-user-roles.md) | update | Updates study user roles in Castor EDC. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from a study in Castor EDC. |

### Survey Package

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Packages](actions/list-survey-packages.md) | read | Retrieves survey packages from a study in Castor EDC. |

### Survey Package Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Package Instance](actions/create-survey-package-instance.md) | create | Creates a survey package instance in Castor EDC. |
| [List Survey Package Instances](actions/list-survey-package-instances.md) | read | Retrieves survey package instances from Castor EDC. |
| [Update Survey Package Instance](actions/update-survey-package-instance.md) | update | Updates a survey package instance in Castor EDC. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users the current Castor EDC user can access. |

