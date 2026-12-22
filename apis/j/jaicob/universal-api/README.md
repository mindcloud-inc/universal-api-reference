# <img src="https://images.mindcloud.co/apps/icons/jaicob_1774554051746.png" alt="Jaicob logo" width="28" height="28"> Jaicob: Universal API

Manage candidates, applications, vacancies, clients, and locations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jaicob/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jaicob.ai
- **Vendor API docs:** https://developers.jaicob.ai/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Candidates](actions/list-candidates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create |  |
| [List Applications](actions/list-applications.md) | read |  |
| [Retrieve Application](actions/retrieve-application.md) | read |  |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Candidate](actions/create-candidate.md) | create |  |
| [List Candidates](actions/list-candidates.md) | read |  |
| [Retrieve Candidate](actions/retrieve-candidate.md) | read |  |
| [Update Candidate](actions/update-candidate.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Retrieve Client](actions/retrieve-client.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Resume](actions/parse-resume.md) | read |  |

### Education

| Action | Operation | Description |
| --- | --- | --- |
| [List Educations](actions/list-educations.md) | read |  |

### Industry

| Action | Operation | Description |
| --- | --- | --- |
| [List Industries](actions/list-industries.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vacancy](actions/create-vacancy.md) | create |  |
| [List Vacancies](actions/list-vacancies.md) | read |  |
| [Retrieve Vacancy](actions/retrieve-vacancy.md) | read |  |
| [Update Vacancy](actions/update-vacancy.md) | update |  |

### Job Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Categories](actions/list-job-categories.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Retrieve Location](actions/retrieve-location.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Seniority

| Action | Operation | Description |
| --- | --- | --- |
| [List Seniorities](actions/list-seniorities.md) | read |  |

