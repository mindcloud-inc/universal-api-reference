# <img src="https://images.mindcloud.co/apps/icons/icon128x128_1776896191826.jpeg" alt="Convert logo" width="28" height="28"> Convert: Universal API

Convert Experiences API wrapper for accounts, projects, experiences, domains, visitors, reports, goals, audiences, and account administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/convert/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.convert.com/
- **Vendor API docs:** https://api.convert.com/doc/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API Keys](actions/list-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convert/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Roles](actions/get-access-roles.md) | read | Retrieves available access roles from Convert. |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves detailed account information from Convert. |
| [List Accounts](actions/get-accounts-list.md) | read | Retrieves the available accounts from Convert. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Convert for an account. |

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audience](actions/get-audience.md) | read | Retrieves an audience from a Convert project. |
| [List Audiences](actions/get-audiences-list.md) | read | Retrieves audiences from a Convert project. |

### Billing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Plans](actions/get-billing-plans.md) | read | Retrieves available billing plans from Convert. |

### Experience

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experience](actions/get-experience.md) | read | Retrieves an experience from a Convert project. |
| [Get Experience By Key](actions/get-experience-by-key.md) | read | Retrieves an experience from Convert by key. |
| [List Experiences](actions/get-experiences-list.md) | read | Retrieves experiences from a Convert project. |

### Experience Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experience Aggregated Report](actions/get-experience-aggregated-report.md) | read | Retrieves an aggregated report for a Convert experience. |

### Experience Report Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experience Report Settings](actions/get-experience-report-settings.md) | read | Retrieves report settings for a Convert experience. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Goal](actions/get-goal.md) | read | Retrieves a goal from a Convert project. |
| [Get Goal By Key](actions/get-goal-by-key.md) | read | Retrieves a goal from Convert by key. |
| [List Goals](actions/get-goals-list.md) | read | Retrieves goals from a Convert project. |

### Hypothesis

| Action | Operation | Description |
| --- | --- | --- |
| [List Hypotheses](actions/get-hypotheses-list.md) | read | Retrieves hypotheses from a Convert project. |
| [Get Hypothesis](actions/get-hypothesis.md) | read | Retrieves a hypothesis from a Convert project. |

### Knowledge Base Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Base Entry](actions/get-knowledge-base.md) | read | Retrieves a knowledge base entry from Convert. |
| [List Knowledge Base Entries](actions/get-knowledge-bases-list.md) | read | Retrieves knowledge base entries from a Convert project. |

### Live Data Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Live Data](actions/get-project-live-data.md) | read | Retrieves live data for a Convert project. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location from a Convert project. |
| [List Locations](actions/get-locations-list.md) | read | Retrieves locations from a Convert project. |

### Observation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Observation](actions/get-observation.md) | read | Retrieves an observation from a Convert project. |
| [List Observations](actions/get-observations-list.md) | read | Retrieves observations from a Convert project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from a Convert account. |
| [List Projects](actions/get-projects-list.md) | read | Retrieves projects from a Convert account. |

### Project History Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project History](actions/get-project-history.md) | read | Retrieves project change history from Convert. |

### Sdk Key

| Action | Operation | Description |
| --- | --- | --- |
| [List SDK Keys](actions/get-sdk-keys-list.md) | read | Retrieves SDK keys from a Convert project. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-user-data.md) | read | Retrieves the current user from Convert. |

### User Access

| Action | Operation | Description |
| --- | --- | --- |
| [List Account User Accesses](actions/get-account-users-accesses-list.md) | read | Retrieves user access entries for a Convert account. |

