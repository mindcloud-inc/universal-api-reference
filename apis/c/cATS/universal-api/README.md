# <img src="https://images.mindcloud.co/apps/icons/c-ats_1774548769491.png" alt="CATS logo" width="28" height="28"> CATS: Universal API

Manage recruiting pipelines, candidates, jobs, and hiring workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cATS/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 45
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://catsone.com/
- **Vendor API docs:** https://docs.catsone.com/api/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site](actions/get-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cATS/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (45)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Candidate Activity](actions/create-candidate-activity.md) | create | Creates a candidate activity in CATS. |
| [List Candidate Activities](actions/list-candidate-activities.md) | read | Retrieves activities for a candidate in CATS. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Candidate](actions/create-candidate.md) | create | Creates a new candidate in CATS. |
| [Delete Candidate](actions/delete-candidate.md) | delete | Deletes an existing candidate from CATS. |
| [Filter Candidates](actions/filter-candidates.md) | read | Finds candidates in CATS by filter criteria. |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves details for a candidate in CATS. |
| [List Candidates](actions/list-candidates.md) | read | Retrieves candidates from the CATS account. |
| [Search Candidates](actions/search-candidates.md) | read | Finds candidates in CATS by search query. |
| [Update Candidate](actions/update-candidate.md) | update | Updates an existing candidate in CATS. |

### Candidate Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate Application](actions/get-candidate-application.md) | read | Retrieves a candidate application from CATS. |
| [List Applications By Candidate](actions/list-applications-by-candidate.md) | read | Retrieves applications for a candidate in CATS. |

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Resume](actions/upload-resume.md) | update | Uploads a resume for a candidate in CATS. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in CATS. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from CATS. |
| [Get Company](actions/get-company.md) | read | Retrieves details for a company in CATS. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from the CATS account. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in CATS by search query. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in CATS. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in CATS. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from CATS. |
| [Get Contact](actions/get-contact.md) | read | Retrieves details for a contact in CATS. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from the CATS account. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in CATS by search query. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in CATS. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Change Job Status](actions/change-job-status.md) | update | Updates the status of a job in CATS. |
| [Create Job](actions/create-job.md) | create | Creates a new job in CATS. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing job from CATS. |
| [Filter Jobs](actions/filter-jobs.md) | read | Finds jobs in CATS by filter criteria. |
| [Get Job](actions/get-job.md) | read | Retrieves details for a job in CATS. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from the CATS account. |
| [Search Jobs](actions/search-jobs.md) | read | Finds jobs in CATS by search query. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in CATS. |

### Job Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Application](actions/get-job-application.md) | read | Retrieves a job application from CATS. |
| [List Applications By Job](actions/list-applications-by-job.md) | read | Retrieves applications for a job in CATS. |

### Job Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Statuses](actions/list-job-statuses.md) | read | Retrieves available job statuses from CATS. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Change Pipeline Status](actions/change-pipeline-status.md) | update | Updates the status of a pipeline in CATS. |
| [Create Pipeline](actions/create-pipeline.md) | create | Creates a new pipeline in CATS. |
| [Delete Pipeline](actions/delete-pipeline.md) | delete | Deletes an existing pipeline from CATS. |
| [Filter Pipelines](actions/filter-pipelines.md) | read | Finds pipelines in CATS by filter criteria. |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves details for a pipeline in CATS. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from the CATS account. |
| [List Pipelines By Candidate](actions/list-pipelines-by-candidate.md) | read | Retrieves pipelines for a candidate in CATS. |
| [Update Pipeline](actions/update-pipeline.md) | update | Updates an existing pipeline in CATS. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves site details from the CATS account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from the CATS account. |

